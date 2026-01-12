# PCAPdroid: Comprehensive Technical Analysis Report
## Network Traffic Capture Architecture for Android Devices

**Report Date:** January 2026  
**Author:** Technical Security Analysis  
**Subject:** PCAPdroid Architecture, Implementation, and AOSP Integration Framework

---

## Executive Summary

PCAPdroid is an open-source, privacy-focused network monitoring and packet capture application for Android devices. Unlike traditional packet capture tools, PCAPdroid operates **without requiring root privileges** by leveraging Android's `VpnService` API to create a local VPN simulation that intercepts and processes network traffic locally on the device. This report provides a deep technical analysis of PCAPdroid's architecture, traffic capture mechanisms, and a comprehensive implementation guide for integrating similar functionality at the AOSP framework level.

**Key Statistics:**
- **License:** GPL-3.0
- **Repository:** https://github.com/emanuele-f/PCAPdroid
- **Primary Language:** Java (51.9%), C (46.9%)
- **Contributors:** 51+ active developers
- **Stars:** 3,300+

---

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [Core Components](#core-components)
3. [Traffic Capture Mechanisms](#traffic-capture-mechanisms)
4. [VPNService Implementation](#vpnservice-implementation)
5. [Layer 4 Proxy Architecture](#layer-4-proxy-architecture)
6. [TLS/HTTPS Decryption](#tlshttps-decryption)
7. [Dump Modes and Export](#dump-modes-and-export)
8. [Root vs Non-Root Modes](#root-vs-non-root-modes)
9. [Technical Limitations](#technical-limitations)
10. [AOSP Framework Integration](#aosp-framework-integration)
11. [Implementation Guide](#implementation-guide)

---

## 1. Architecture Overview

### 1.1 High-Level Architecture

PCAPdroid's architecture is built on a **local VPN simulation model** rather than connecting to remote VPN servers. The application intercepts traffic at the network stack level using Android's VPN APIs and processes it locally.

```
┌─────────────────────────────────────────────────────────┐
│                    Android Applications                  │
│  (System Apps, User Apps, Services)                      │
└──────────────────┬──────────────────────────────────────┘
                   │
                   ├─── Socket Connections (L4)
                   │
                   ▼
        ┌──────────────────────────┐
        │   VpnService Interface    │
        │   (Android System)        │
        └────────┬─────────────────┘
                 │
                 ├─── Network Traffic Interception
                 │
                 ▼
        ┌──────────────────────────────────────┐
        │     PCAPdroid Processing Engine       │
        ├────────────────────────────────────────┤
        │  - L4 Proxy (TCP/UDP)                 │
        │  - Packet Reconstruction              │
        │  - TLS MITM (Optional)                │
        │  - Traffic Analysis (nDPI)            │
        │  - PCAP Generation                    │
        └─────────┬──────────────────────────┘
                  │
        ┌─────────┴──────────────────┐
        │                            │
        ▼                            ▼
    ┌────────────┐          ┌──────────────────┐
    │ Internet   │          │ Local Storage/   │
    │ Connection │          │ Remote Export    │
    └────────────┘          │ (PCAP/PCAPng)    │
                            └──────────────────┘
```

### 1.2 Key Design Principles

- **Non-Root Operation:** Uses VpnService API, accessible to all apps
- **Local Processing:** All traffic processing occurs on-device
- **L4 Proxying:** Reconstructs TCP/UDP connections at the application layer
- **Transparent Operation:** Apps continue to function normally
- **Metadata Extraction:** Deep packet inspection (DPI) for connection analysis

---

## 2. Core Components

### 2.1 Primary Components

#### 2.1.1 VpnService Adapter
- **Purpose:** Intercepts all network traffic from Android apps
- **Mechanism:** Registers as a VPN system service
- **Privileges:** Works with standard app permissions, no root required
- **Interface:** Android system provides all traffic to this service

#### 2.1.2 L4 Proxy (zdtun)
- **Technology:** Minimal TCP/IP stack implementation (zdtun library)
- **Functionality:** 
  - Reconstructs TCP and UDP connections
  - Maintains socket state machines
  - Emulates TCP features (window, SEQ/ACK numbers)
  - Creates "fake" IP/L4 headers to satisfy application expectations
- **Language:** C for performance optimization

#### 2.1.3 Traffic Analyzer (nDPI)
- **Purpose:** Deep Packet Inspection (DPI)
- **Capabilities:**
  - Protocol identification (HTTP, HTTPS, DNS, SSH, etc.)
  - SNI (Server Name Indication) extraction
  - HTTP metadata extraction
  - DNS query/response analysis
  - GeoIP and ASN lookups

#### 2.1.4 TLS/HTTPS Decryption Engine
- **Technology:** mitmproxy integration
- **Mode:** Man-in-the-Middle (MITM) proxy
- **Function:** Intercepts TLS handshakes and decrypts traffic
- **Output:** SSLKEYLOGFILE for external analysis

#### 2.1.5 PCAP Export Module
- **Formats Supported:**
  - PCAP (standard format)
  - PCAPng (with TLS secrets embedding)
- **Export Methods:**
  - Local file storage
  - HTTP server (port 8080 by default)
  - UDP streaming (remote capture)
  - Direct download via browser

#### 2.1.6 Connection Logger & Database
- **Storage:** In-memory connection log
- **Limit:** Rings buffer when capacity reached
- **Metadata Stored:**
  - Source/destination IP addresses
  - Source/destination ports
  - Protocol type (TCP/UDP)
  - Application package name
  - Connection timestamps
  - SNI/hostname information
  - HTTP URLs and methods
  - Remote ASN and country

### 2.2 Third-Party Libraries

| Library | Purpose | Language |
|---------|---------|----------|
| **nDPI** | Deep packet inspection, protocol detection | C |
| **mitmproxy** | TLS/HTTPS man-in-the-middle proxy | Python |
| **zdtun** | Minimal TCP/IP stack for L4 proxying | C |
| **GeoIP Database** | Country/ASN lookups | Data file |

---

## 3. Traffic Capture Mechanisms

### 3.1 Non-Root Traffic Capture Flow

**Step-by-Step Process:**

```
1. Application Layer (App)
   └─ App creates socket connection: 192.168.1.100:54321 → 8.8.8.8:443

2. VpnService Interception
   └─ VpnService intercepts at network stack level
   └─ Traffic redirected to PCAPdroid process

3. PCAPdroid Processing
   ├─ Packet received from app
   ├─ Original connection info extracted: (saddr1:sport1 → daddr:dport)
   ├─ New proxied connection created: (saddr2:sport2 → daddr:dport)
   ├─ Fake TCP/IP headers generated to satisfy app
   └─ Connection tracked in memory

4. Proxy Connection
   └─ PCAPdroid creates real socket to remote server
   └─ Data exchange: app ↔ PCAPdroid ↔ Internet

5. PCAP Recording
   ├─ Original connection (app → PCAPdroid) recorded
   ├─ Modified headers inserted (fake sequence numbers, etc.)
   ├─ L7 payload remains untouched
   └─ Stored in PCAP format or exported

6. Response Path
   └─ Remote server response received
   └─ Emulated TCP features applied
   └─ Response sent to app with fake headers
   └─ Connection logged
```

### 3.2 Root Mode Traffic Capture

When PCAPdroid runs on a rooted device:

- **Direct Packet Capture:** Uses raw sockets to capture actual kernel traffic
- **No Proxying Overhead:** Captures true packet-level data
- **Multi-VPN Support:** Can run alongside other VPN applications
- **Access Methods:**
  - `ioctl()` calls on raw sockets
  - BPF (Berkeley Packet Filter) for packet filtering
  - Direct access to `/proc/net/` for connection state

### 3.3 Traffic Interception Points

```
Kernel Network Stack
    ↓
Firewall/Netfilter (if custom kernel)
    ↓
VpnService Handler (PCAPdroid)
    ↓
Application-Level Processing
```

---

## 4. VPNService Implementation

### 4.1 Android VpnService API Overview

The `VpnService` class provides:

```java
// Establish VPN interface
ParcelFileDescriptor fd = builder
    .addAddress("192.0.2.1", 24)  // Virtual subnet
    .addDnsServer("8.8.8.8")
    .addRoute("0.0.0.0", 0)       // Route all traffic
    .establish();
```

**Key Methods:**
- `Builder.establish()` - Creates virtual network interface
- `Builder.addAddress()` - Assigns VPN IP address
- `Builder.addRoute()` - Routes traffic through VPN
- `Builder.addDnsServer()` - Sets DNS resolver

### 4.2 Virtual Network Interface Creation

PCAPdroid creates a virtual network interface (`tun0` typically) with:

- **Virtual IP:** 192.0.2.1/24 (Example From RFC 5737)
- **MTU:** Standard 1500 bytes
- **Route Destination:** 0.0.0.0/0 (all traffic)
- **DNS Configuration:** System DNS or custom resolver

### 4.3 Packet Flow Through VpnService

```
1. App Socket Creation
   └─ App: socket(AF_INET, SOCK_STREAM, IPPROTO_TCP)

2. VpnService Bind
   └─ System routes to virtual interface (tun0)
   └─ Packet received by VpnService handler

3. Data Reception
   └─ PCAPdroid reads from ParcelFileDescriptor
   └─ Raw IP packets received

4. Packet Parsing
   └─ Extract IP header (src, dst, protocol)
   └─ Extract L4 header (TCP/UDP ports)
   └─ Extract L7 payload

5. Connection State Management
   └─ Track connection in state table
   └─ Maintain TCP sequence numbers (fake)
   └─ Update flow statistics

6. Outbound Routing
   └─ Create real socket to remote server
   └─ Send data with actual IP headers
   └─ Receive response

7. Response Forwarding
   └─ Modify response headers with fake TCP info
   └─ Write back to virtual interface
   └─ App receives response
```

### 4.4 Permission Requirements

```xml
<!-- AndroidManifest.xml -->
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.BIND_VPN_SERVICE" />
<uses-permission android:name="android.permission.CHANGE_NETWORK_STATE" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
```

---

## 5. Layer 4 Proxy Architecture

### 5.1 TCP Proxying Mechanism

#### Connection Establishment

```
Original Connection:          Proxied Connection:
Client App                    PCAPdroid → Internet Server
  │                                │
  ├─ SYN                          ├─ SYN
  │  (seq=1000)                   │  (seq=5000)
  │                                │
  ├─ SYN-ACK                       ├─ SYN-ACK
  │  (seq=2000, ack=1001)         │  (seq=6000, ack=5001)
  │                                │
  └─ ACK                           └─ ACK
     (seq=1001, ack=2001)            (seq=5001, ack=6001)
```

#### Header Emulation

PCAPdroid must emulate TCP features:

```c
// Pseudo-code for TCP header generation
struct tcp_header {
    uint16_t src_port;           // Original port
    uint16_t dst_port;           // Destination port
    uint32_t seq_number;         // Fake: emulated value
    uint32_t ack_number;         // Fake: emulated value
    uint16_t window_size;        // Fake: typical 65535
    uint16_t checksum;           // Fake: zeroed or calculated
    uint16_t urgent_ptr;         // Fake: 0
    uint8_t flags;               // ACK, FIN, SYN, etc.
};

// App expects to receive:
// - Correct sequence numbers for its outgoing packets
// - Correct acknowledgment numbers for incoming data
// - Valid window size for flow control
```

### 5.2 UDP Proxying Mechanism

UDP is stateless, so proxying is simpler:

```
Original Datagram:            Proxied Datagram:
Client App                    PCAPdroid → Internet Server
  │                                │
  └─ UDP Packet                   └─ UDP Packet
     (sport=54321, dport=53)         (sport=random, dport=53)
     content: DNS query              content: DNS query (same)


Response Datagram:
Server → PCAPdroid
  │
  └─ UDP Packet
     (sport=53, dport=random)
     content: DNS response


Forwarded Response:
PCAPdroid → Client App
  │
  └─ UDP Packet
     (sport=53, dport=54321)
     content: DNS response (same)
```

### 5.3 State Machine

```
TCP_STATE_LISTEN
    │
    ├─ App: SYN
    ▼
TCP_STATE_SYN_SENT
    │
    ├─ Server: SYN-ACK
    ▼
TCP_STATE_ESTABLISHED
    │
    ├─ Bidirectional: Data exchange
    ▼
TCP_STATE_FIN_WAIT_1
    │
    ├─ Either side: FIN
    ▼
TCP_STATE_CLOSED
```

### 5.4 Connection Tracking

```java
// Conceptual connection tracking
Map<ConnectionKey, ConnectionState> connections;

class ConnectionKey {
    InetAddress srcAddr;
    InetAddress dstAddr;
    int srcPort;
    int dstPort;
    int protocol;  // IPPROTO_TCP, IPPROTO_UDP
}

class ConnectionState {
    long createdTime;
    long lastSeen;
    long bytesSent;
    long bytesReceived;
    int tcpState;
    String appPackageName;
    String protocol;  // HTTP, HTTPS, DNS, etc.
    String hostname;  // SNI or DNS name
}
```

---

## 6. TLS/HTTPS Decryption

### 6.1 MITM Proxy Architecture

PCAPdroid integrates **mitmproxy** for TLS interception:

```
Client App (with PCAPdroid CA cert installed)
    │
    └─ TLS ClientHello
        │
        ▼
    PCAPdroid (MITM Proxy)
        │
        ├─ Intercept ClientHello
        ├─ Generate fake certificate (app hostname)
        ├─ Send fake certificate to app
        ├─ Decrypt app's TLS data
        │
        └─ Forward to real server
            │
            └─ TLS ServerHello
                │
                ▼
            Internet Server
                │
                └─ Send encrypted response
                    │
                    ▼
            PCAPdroid
                │
                ├─ Decrypt response
                ├─ Re-encrypt with fake cert
                │
                └─ Send to app
```

### 6.2 Certificate Installation

```
1. Generate Root CA Certificate
   └─ PCAPdroid creates self-signed CA cert
   └─ Stored in app's data directory

2. Install to System Trust Store (Rooted devices)
   └─ Move certificate to /system/etc/security/cacerts/
   └─ All apps trust this certificate

3. User Trust Store (Non-rooted)
   └─ Certificate installed to user's certificate store
   └─ Apps must explicitly trust this store
   └─ Not all apps accept user-installed certificates

4. Per-App Certificate Pinning Bypass
   └─ Some apps implement certificate pinning
   └─ PCAPdroid must disable pinning (requires app modification or Frida)
```

### 6.3 SSLKEYLOGFILE Export

PCAPdroid exports the TLS session keys in SSLKEYLOGFILE format:

```
# SSLKEYLOGFILE format (NSS Key Log Format)
# used in pcap-tls-keylogfile by Wireshark
CLIENT_RANDOM <CLIENT_RANDOM_BYTES> <MASTER_SECRET>

CLIENT_RANDOM 5f8b3c2a1d4e9f7b6c5a3e2d1f9b7c5a 
              8f7e6d5c4b3a2f1e0d9c8b7a6f5e4d3c2b1a0f9e8d7c6b5a4f3e2d1c0b9a8f

# These keys allow Wireshark to decrypt the HTTPS traffic
# even without the private key
```

### 6.4 Decryption Workflow

```java
// Pseudo-code for TLS decryption integration
public void enableTLSDecryption(String targetApp) {
    // 1. Install mitmproxy CA certificate
    installCertificateToDevice();
    
    // 2. Create mitmproxy process
    Process mitmproxy = startMitmproxy(8080);  // SOCKS5 proxy
    
    // 3. Route target app through mitmproxy
    routeAppTrafficToProxy(targetApp, 8080);
    
    // 4. Enable SSLKEYLOGFILE export
    enableKeyLogging("/data/local/tmp/sslkeys.log");
    
    // 5. App connections now flow through:
    // app → PCAPdroid → mitmproxy → Internet
    
    // 6. Export keys for Wireshark analysis
    exportSSLKeyLogFile("sslkeys.log");
}
```

### 6.5 App-Specific Decryption

PCAPdroid allows selecting specific apps for decryption:

```
Available Apps:
├─ Chrome
├─ Twitter
├─ Instagram
├─ Gmail
└─ ... (system + user apps)

Selected for Decryption:
✓ Chrome
✓ Twitter
✓ Gmail

Not Decrypted:
✗ Instagram (certificate pinning prevents)
✗ Banking App (security restrictions)
```

---

## 7. Dump Modes and Export

### 7.1 Supported Dump Modes

#### 7.1.1 PCAP File Format

**Characteristics:**
- Standard pcap format (libpcap)
- Packet headers: Ethernet, IP (v4/v6), TCP/UDP, Application
- Limitations: 
  - No TLS key embedding
  - Layer 2 (MAC address) information absent (non-root)
  - Packet reassembly required for analysis

**PCAP Header Structure:**
```c
struct pcap_file_header {
    uint32_t magic;           // 0xA1B2C3D4
    uint16_t version_major;   // 2
    uint16_t version_minor;   // 4
    int32_t  thiszone;        // GMT to local correction
    uint32_t sigfigs;         // Accuracy of timestamps
    uint32_t snaplen;         // Maximum packet size
    uint32_t network;         // Data link type (LINKTYPE_RAW=101)
};

struct pcap_packet_header {
    uint32_t ts_sec;          // Timestamp seconds
    uint32_t ts_usec;         // Timestamp microseconds
    uint32_t incl_len;        // Included data length
    uint32_t orig_len;        // Original packet length
};
```

#### 7.1.2 PCAPng Format

**Advantages:**
- Modern format with metadata support
- Embeds TLS secrets directly
- Per-packet annotations
- Interface information
- Better for complex captures

**PCAPng Section Types:**
```
- Section Header Block (SHB)
- Interface Description Block (IDB)
- Packet Block (PB)
- Custom Block (CB) - TLS secrets stored here
```

### 7.2 Export Methods

#### 7.2.1 Local File Storage

```
Export to: /sdcard/Download/capture.pcap
Permissions: WRITE_EXTERNAL_STORAGE
Size Limit: Available device storage
Real-time: No (file closed after capture stops)
```

#### 7.2.2 HTTP Server Export

**Configuration:**
```
HTTP Server Port: 8080
URL: http://192.168.x.x:8080/download
Authentication: None (security risk)
Streaming: Yes (real-time download)
```

**Warning:** Any device on the local network can download traffic without authentication.

#### 7.2.3 UDP Stream Export

**Configuration:**
```
Receiver IP: 192.168.x.x
Receiver Port: 5000
Protocol: UDP
Format: Raw PCAP packets
Latency: Very low (<10ms)
```

**Use Case:** Real-time analysis with remote Wireshark instance.

#### 7.2.4 Remote HTTP Receiver

```
Receiver Endpoint: http://analysis.example.com/api/upload
Method: POST multipart/form-data
Payload: PCAP file chunks
```

### 7.3 Export Configuration

```java
public enum DumpMode {
    NONE,              // No export
    PCAP_FILE,         // Local PCAP file
    PCAPNG_FILE,       // Local PCAPng file
    HTTP_SERVER,       // Built-in HTTP server
    UDP_EXPORT,        // UDP stream to remote
    HTTP_RECEIVER      // HTTP POST to remote endpoint
}

public class ExportConfig {
    public String httpServerPort = "8080";
    public String udpReceiverIP = "";
    public int udpReceiverPort = 0;
    public String httpReceiverURL = "";
    public boolean includePayload = true;
    public boolean compressData = false;
}
```

---

## 8. Root vs Non-Root Modes

### 8.1 Non-Root Mode (Standard Operation)

**Mechanism:**
- VpnService API only
- No kernel modification
- Synthetic packet headers

**Advantages:**
- Works on all Android devices
- No security vulnerabilities
- Reversible (just uninstall)

**Disadvantages:**
- L3/L4 header modifications
- Traffic overhead (~3-5%)
- Cannot capture incoming unsolicited packets
- Packet size alterations

**Traffic Modifications:**
```
Original App:                    Modified PCAP:
src: 192.168.1.100              src: 192.0.2.100 (virtual subnet)
dst: 8.8.8.8                    dst: 8.8.8.8 (same)
sport: 54321                     sport: 54321 (reconstructed)
dport: 443                       dport: 443 (same)
seq_num: 1000                    seq_num: synthetic (app-controlled)
ack_num: 5000                    ack_num: synthetic (fake)
```

### 8.2 Root Mode (Advanced Operation)

**Requirements:**
- Rooted Android device (su binary, or custom kernel)
- SELinux modifications (permissive mode)
- Direct kernel access

**Implementation Options:**

#### Option A: Raw Socket Capture
```c
// Requires: CAP_NET_RAW capability
int sock = socket(AF_PACKET, SOCK_RAW, htons(ETH_P_ALL));
// Captures all packets at L2 level
// Includes: Ethernet headers, real IP headers
```

#### Option B: BPF (Berkeley Packet Filter)
```c
// Attach BPF to socket
struct sock_fprog bpf_program;
// Compiled filter bytecode
setsockopt(sock, SOL_SOCKET, SO_ATTACH_FILTER, &bpf_program);
```

#### Option C: iptables/netfilter Hooking
```bash
# Redirect traffic to pcapd daemon
iptables -t nat -A PREROUTING -j REDIRECT --to-port 8080
```

**Advantages:**
- True packet capture (no modifications)
- Packet-level accuracy
- Can operate with other VPN apps
- Access to Layer 2 information
- Exact sequence numbers

**Implementation via pcapd Daemon:**
```
PCAPdroid (user-space)
    │
    └─ IPC (UNIX socket)
        │
        ▼
pcapd daemon (runs as root)
    │
    ├─ Raw socket access
    ├─ Packet capture via BPF
    ├─ Traffic forwarding
    │
    └─ Return PCAP data to user-space app
```

### 8.3 Comparison Table

| Feature | Non-Root | Root |
|---------|----------|------|
| **Header Accuracy** | Synthetic | True |
| **Layer 2 Info** | No | Yes |
| **Concurrent VPN** | No | Yes |
| **Packet Analysis** | Per-packet unreliable | Accurate |
| **Performance Overhead** | 3-5% | <1% |
| **Installation** | Simple | Requires rooting |
| **Security Risk** | Low | High |
| **Device Modification** | None | Permanent |

---

## 9. Technical Limitations

### 9.1 Non-Root Mode Limitations

#### 9.1.1 Packet Reconstruction Issues

```
Problem: L4 socket proxying aggregates packets
Result: Multiple packets from server may arrive as single packet

Example:
Server sends: [Packet1: 1000 bytes] [Packet2: 500 bytes]
PCAPdroid receives: One read() call with 1500 bytes
PCAP generated: [One packet: 1500 bytes]
Analysis: Packet-level timing information lost
```

#### 9.1.2 TCP Features Not Preserved

```
Lost Information:
├─ TCP_NODELAY flag settings
├─ MSS (Maximum Segment Size)
├─ TCP timestamps
├─ Window scaling
├─ SACK (Selective ACK) state
└─ Congestion control state
```

#### 9.1.3 Incoming Unsolicited Packets

```
Limitation: Only outgoing connections captured
Cannot capture:
├─ Incoming UDP packets (stateless)
├─ Reverse TCP connections
├─ Multicast packets
└─ Broadcast packets
```

### 9.2 Compatibility Issues

#### 9.2.1 Certificate Pinning

**Problem:** Apps that verify certificate fingerprints fail

**Solutions:**
1. Root device and install CA cert system-wide
2. Use Frida instrumentation to disable pinning
3. Intercept at bytecode level (xposed modules)

#### 9.2.2 Website Loading Issues

Some websites may fail to load because:
- Certificate pinning validation
- TLS version mismatch
- Custom certificate verification
- Time synchronization issues

**Workaround:** Disable TLS decryption for non-target apps

### 9.3 Performance Considerations

**Memory Usage:**
```
Per-connection overhead: ~5-10 KB
Maximum connections tracked: 1000-2000
Ring buffer: Oldest connections discarded when full
Memory spike during export: 2-3x traffic volume
```

**CPU Usage:**
```
Idle: <1% (no traffic)
Active capture: 5-15% (depends on packet rate)
TLS decryption: Additional 10-20%
Traffic analysis (nDPI): 5-10%
```

**Network Overhead:**
```
Header modification: +40-60 bytes per packet
Layer 4 proxy overhead: 3-5% throughput reduction
TLS renegotiation: Additional latency
```

### 9.4 Data Accuracy Issues

#### 9.4.1 Packet Loss

```
Scenarios:
├─ Buffer overflow: Ring buffer full
├─ Processing lag: nDPI analysis delays
├─ Memory constraints: Ring buffer size limited
└─ App termination: Capture stops
```

#### 9.4.2 Timing Distortion

```
Real packet timing:  ├─ 100μs ─┤ 50μs
PCAP timing:        └─ Reconstructed based on app's socket recv() calls
```

---

## 10. AOSP Framework Integration

### 10.1 Framework-Level Integration Points

PCAPdroid functionality can be integrated into AOSP at various levels:

#### 10.1.1 System Service (Recommended)

```
NetworkStackService
    │
    ├─ Existing: ConnectivityService, NetworkPolicyService
    │
    └─ New: PacketCaptureService (framework-level)
        │
        ├─ VPN interception management
        ├─ Packet processing engine
        ├─ Traffic analysis
        └─ Export management
```

#### 10.1.2 Native C/C++ Layer

```
frameworks/
├── base/
│   ├── services/
│   │   ├── core/java/com/android/server/
│   │   │   └── PacketCaptureService.java (new)
│   │   │
│   │   └── jni/
│   │       └── com_android_server_PacketCaptureService.cpp (new)
│   │
│   └── native/
│       ├── libs/
│       │   └── pcapture/ (new)
│       │       ├── packet_processor.h
│       │       ├── packet_processor.c
│       │       ├── l4_proxy.h
│       │       ├── l4_proxy.c
│       │       └── traffic_analyzer.c
│       │
│       └── include/
│           └── pcapture/
│               └── pcapture.h
```

#### 10.1.3 Kernel Module (Optional)

```
kernel/
├── drivers/
│   └── net/
│       └── pcapture_driver.c (optional, for true packet capture)
```

### 10.2 Permission Model

```xml
<!-- Define new permissions for AOSP packet capture -->
<permission
    android:name="android.permission.CAPTURE_NETWORK_TRAFFIC"
    android:protectionLevel="signature|privileged"
    android:label="Capture network traffic"
    android:description="Allows app to capture and analyze network traffic"
/>

<permission
    android:name="android.permission.ACCESS_PACKET_CAPTURE_SERVICE"
    android:protectionLevel="signature|privileged"
/>
```

### 10.3 Service Definition

```xml
<!-- frameworks/base/core/res/AndroidManifest.xml -->
<service
    android:name="com.android.server.PacketCaptureService"
    android:permission="android.permission.CAPTURE_NETWORK_TRAFFIC"
/>
```

---

## 11. Implementation Guide

### 11.1 AOSP Framework Integration - Step-by-Step

#### Step 1: Create Framework Service

**File:** `frameworks/base/services/core/java/com/android/server/PacketCaptureService.java`

```java
package com.android.server;

import android.content.Context;
import android.net.VpnService;
import android.os.Handler;
import android.os.Looper;
import android.os.ParcelFileDescriptor;
import android.util.Log;

import java.io.IOException;
import java.net.InetAddress;
import java.util.HashMap;
import java.util.Map;

/**
 * AOSP Framework-level Packet Capture Service
 * Provides centralized traffic capture for system apps and analysis
 */
public class PacketCaptureService {
    private static final String TAG = "PacketCaptureService";
    
    private Context mContext;
    private Handler mHandler;
    private VpnService mVpnService;
    private ParcelFileDescriptor mTunFd;
    private volatile boolean mIsCapturing;
    
    // Traffic statistics
    private final Map<String, TrafficStats> mTrafficStatsMap = new HashMap<>();
    
    // Connection tracking
    private final Map<ConnectionKey, ConnectionMetadata> mConnections = 
        new HashMap<>();
    
    public PacketCaptureService(Context context) {
        mContext = context;
        mHandler = new Handler(Looper.getMainLooper());
        mIsCapturing = false;
    }
    
    /**
     * Start packet capture with specified configuration
     */
    public void startCapture(PacketCaptureConfig config) {
        if (mIsCapturing) {
            Log.w(TAG, "Capture already running");
            return;
        }
        
        try {
            // Create virtual network interface
            setupVpnInterface(config);
            
            // Start packet processing thread
            startPacketProcessing();
            
            mIsCapturing = true;
            Log.i(TAG, "Packet capture started");
            
        } catch (IOException e) {
            Log.e(TAG, "Failed to start capture", e);
        }
    }
    
    /**
     * Setup virtual VPN interface
     */
    private void setupVpnInterface(PacketCaptureConfig config) 
            throws IOException {
        
        // Create VPN builder
        VpnService.Builder builder = new VpnService.Builder()
            .setSession("PacketCaptureSession")
            
            // Virtual subnet assignment
            .addAddress(config.getVirtualIp(), config.getSubnetMask())
            
            // Route all traffic through VPN
            .addRoute("0.0.0.0", 0)
            
            // DNS configuration
            .addDnsServer(config.getDnsServer())
            
            // MTU setting
            .setMtu(1500)
            
            // Optional: Application filter
            .addDisallowedApplication("com.android.systemui");
        
        // Establish interface
        mTunFd = builder.establish();
        
        if (mTunFd == null) {
            throw new IOException("Failed to establish VPN interface");
        }
        
        Log.d(TAG, "VPN interface established: fd=" + mTunFd.getFd());
    }
    
    /**
     * Start packet processing thread
     */
    private void startPacketProcessing() {
        Thread processingThread = new Thread(() -> {
            processPackets();
        }, "PacketCaptureProcessor");
        
        processingThread.setPriority(Thread.NORM_PRIORITY + 1);
        processingThread.start();
    }
    
    /**
     * Main packet processing loop
     */
    private void processPackets() {
        byte[] packet = new byte[32768];  // Max packet size
        
        while (mIsCapturing) {
            try {
                // Read packet from virtual interface
                int bytesRead = mTunFd.getFileDescriptor().getFileDescriptor();
                
                // Note: Actual read implementation requires JNI
                // Placeholder for conceptual flow
                
                if (bytesRead > 0) {
                    // Parse packet
                    PacketInfo info = parsePacket(packet, bytesRead);
                    
                    // Track connection
                    trackConnection(info);
                    
                    // Update statistics
                    updateStats(info);
                    
                    // Log if enabled
                    if (info.appPackage != null) {
                        Log.v(TAG, String.format(
                            "%s: %s:%d -> %s:%d (%s)",
                            info.appPackage,
                            info.srcIp,
                            info.srcPort,
                            info.dstIp,
                            info.dstPort,
                            info.protocol
                        ));
                    }
                    
                    // Route through L4 proxy
                    routeToProxy(info);
                }
                
            } catch (Exception e) {
                Log.e(TAG, "Error processing packet", e);
            }
        }
    }
    
    /**
     * Parse IP packet header
     */
    private PacketInfo parsePacket(byte[] data, int len) {
        PacketInfo info = new PacketInfo();
        
        if (len < 20) return info;  // Minimum IP header
        
        // Version and header length
        int version = (data[0] >> 4) & 0x0F;
        info.ipVersion = version;
        
        // Protocol field (offset 9)
        int protocol = data[9] & 0xFF;
        info.protocol = getProtocolName(protocol);
        
        // Source IP (offset 12)
        info.srcIp = String.format("%d.%d.%d.%d",
            data[12] & 0xFF,
            data[13] & 0xFF,
            data[14] & 0xFF,
            data[15] & 0xFF
        );
        
        // Destination IP (offset 16)
        info.dstIp = String.format("%d.%d.%d.%d",
            data[16] & 0xFF,
            data[17] & 0xFF,
            data[18] & 0xFF,
            data[19] & 0xFF
        );
        
        // Parse L4 headers (TCP/UDP)
        if (protocol == 6) {  // TCP
            int headerLen = (data[0] & 0x0F) * 4;
            info.srcPort = ((data[headerLen] & 0xFF) << 8) | 
                          (data[headerLen + 1] & 0xFF);
            info.dstPort = ((data[headerLen + 2] & 0xFF) << 8) | 
                          (data[headerLen + 3] & 0xFF);
        } else if (protocol == 17) {  // UDP
            int headerLen = (data[0] & 0x0F) * 4;
            info.srcPort = ((data[headerLen] & 0xFF) << 8) | 
                          (data[headerLen + 1] & 0xFF);
            info.dstPort = ((data[headerLen + 2] & 0xFF) << 8) | 
                          (data[headerLen + 3] & 0xFF);
        }
        
        info.length = len;
        return info;
    }
    
    /**
     * Track connection in state table
     */
    private void trackConnection(PacketInfo info) {
        ConnectionKey key = new ConnectionKey(
            info.srcIp,
            info.srcPort,
            info.dstIp,
            info.dstPort,
            info.protocol
        );
        
        if (!mConnections.containsKey(key)) {
            ConnectionMetadata metadata = new ConnectionMetadata();
            metadata.createdTime = System.currentTimeMillis();
            metadata.protocol = info.protocol;
            metadata.state = "ESTABLISHED";
            
            mConnections.put(key, metadata);
        }
        
        // Update last seen
        mConnections.get(key).lastSeen = System.currentTimeMillis();
        mConnections.get(key).bytesSent += info.length;
    }
    
    /**
     * Update traffic statistics
     */
    private void updateStats(PacketInfo info) {
        String appPackage = info.appPackage;
        if (appPackage == null) return;
        
        TrafficStats stats = mTrafficStatsMap.getOrDefault(
            appPackage,
            new TrafficStats()
        );
        
        stats.bytesSent += info.length;
        stats.packetsSent++;
        stats.lastActivity = System.currentTimeMillis();
        
        mTrafficStatsMap.put(appPackage, stats);
    }
    
    /**
     * Route packet through L4 proxy
     */
    private void routeToProxy(PacketInfo info) {
        // Placeholder for proxy implementation
        // Would route to L4 proxy (zdtun) for connection establishment
    }
    
    /**
     * Get protocol name from protocol number
     */
    private String getProtocolName(int protocol) {
        switch (protocol) {
            case 6: return "TCP";
            case 17: return "UDP";
            case 1: return "ICMP";
            default: return "OTHER";
        }
    }
    
    /**
     * Stop packet capture
     */
    public void stopCapture() {
        mIsCapturing = false;
        if (mTunFd != null) {
            try {
                mTunFd.close();
            } catch (IOException e) {
                Log.e(TAG, "Error closing TUN fd", e);
            }
        }
        Log.i(TAG, "Packet capture stopped");
    }
    
    /**
     * Get traffic statistics for app
     */
    public TrafficStats getStats(String appPackage) {
        return mTrafficStatsMap.get(appPackage);
    }
    
    /**
     * Data classes
     */
    public static class PacketInfo {
        public int ipVersion;
        public String protocol;
        public String srcIp;
        public String dstIp;
        public int srcPort;
        public int dstPort;
        public String appPackage;
        public int length;
    }
    
    public static class ConnectionKey {
        private final String srcIp, dstIp, protocol;
        private final int srcPort, dstPort;
        
        public ConnectionKey(String srcIp, int srcPort, 
                           String dstIp, int dstPort, String protocol) {
            this.srcIp = srcIp;
            this.srcPort = srcPort;
            this.dstIp = dstIp;
            this.dstPort = dstPort;
            this.protocol = protocol;
        }
        
        @Override
        public int hashCode() {
            return (srcIp + ":" + srcPort + "->" + dstIp + ":" + dstPort 
                + ":" + protocol).hashCode();
        }
        
        @Override
        public boolean equals(Object obj) {
            if (!(obj instanceof ConnectionKey)) return false;
            ConnectionKey other = (ConnectionKey) obj;
            return srcIp.equals(other.srcIp) && 
                   srcPort == other.srcPort &&
                   dstIp.equals(other.dstIp) &&
                   dstPort == other.dstPort &&
                   protocol.equals(other.protocol);
        }
    }
    
    public static class ConnectionMetadata {
        public long createdTime;
        public long lastSeen;
        public String protocol;
        public String state;
        public long bytesSent;
    }
    
    public static class TrafficStats {
        public long bytesSent;
        public long packetsSent;
        public long lastActivity;
    }
    
    public static class PacketCaptureConfig {
        private String virtualIp = "192.0.2.1";
        private int subnetMask = 24;
        private String dnsServer = "8.8.8.8";
        
        public String getVirtualIp() { return virtualIp; }
        public int getSubnetMask() { return subnetMask; }
        public String getDnsServer() { return dnsServer; }
    }
}
```

#### Step 2: Create JNI Interface for Packet Reading

**File:** `frameworks/base/services/core/jni/com_android_server_PacketCaptureService.cpp`

```cpp
#include <jni.h>
#include <unistd.h>
#include <fcntl.h>
#include <sys/ioctl.h>
#include <net/if.h>
#include <netinet/in.h>
#include <android/log.h>

#define LOG_TAG "PacketCaptureService-JNI"
#define LOGI(...) __android_log_print(ANDROID_LOG_INFO, LOG_TAG, __VA_ARGS__)
#define LOGE(...) __android_log_print(ANDROID_LOG_ERROR, LOG_TAG, __VA_ARGS__)

/**
 * Read packet from TUN interface
 * 
 * @param env JNI environment
 * @param clazz Class reference
 * @param tunFd TUN device file descriptor
 * @param buffer Byte buffer to read into
 * 
 * @return Number of bytes read, or -1 on error
 */
static jint readPacket(JNIEnv* env, jclass clazz, jint tunFd, 
                       jbyteArray buffer) {
    jbyte* buf = env->GetByteArrayElements(buffer, nullptr);
    jsize bufLen = env->GetArrayLength(buffer);
    
    if (!buf) {
        LOGE("Failed to get array elements");
        return -1;
    }
    
    // Read from TUN interface
    ssize_t bytesRead = read(tunFd, buf, bufLen);
    
    env->ReleaseByteArrayElements(buffer, buf, 0);
    
    if (bytesRead < 0) {
        LOGE("read() failed: %s", strerror(errno));
        return -1;
    }
    
    return (jint)bytesRead;
}

/**
 * Write packet to TUN interface
 * 
 * @param env JNI environment
 * @param clazz Class reference
 * @param tunFd TUN device file descriptor
 * @param buffer Byte buffer to write
 * 
 * @return Number of bytes written
 */
static jint writePacket(JNIEnv* env, jclass clazz, jint tunFd,
                        jbyteArray buffer) {
    jbyte* buf = env->GetByteArrayElements(buffer, nullptr);
    jsize bufLen = env->GetArrayLength(buffer);
    
    if (!buf) {
        LOGE("Failed to get array elements");
        return -1;
    }
    
    ssize_t bytesWritten = write(tunFd, buf, bufLen);
    
    env->ReleaseByteArrayElements(buffer, buf, JNI_ABORT);
    
    return (jint)bytesWritten;
}

/**
 * Parse TCP/UDP ports from packet
 */
static jintArray parsePorts(JNIEnv* env, jclass clazz, 
                            jbyteArray packet) {
    jbyte* pkt = env->GetByteArrayElements(packet, nullptr);
    jsize pktLen = env->GetArrayLength(packet);
    
    if (pktLen < 20) {  // Minimum IP header
        env->ReleaseByteArrayElements(packet, pkt, JNI_ABORT);
        return nullptr;
    }
    
    jintArray result = env->NewIntArray(2);
    jint ports[2];
    
    // IP header length
    int ihl = (pkt[0] & 0x0F) * 4;
    
    // Protocol (TCP=6, UDP=17)
    int protocol = pkt[9];
    
    if (protocol == 6 || protocol == 17) {
        // Parse L4 ports
        ports[0] = ((pkt[ihl] & 0xFF) << 8) | (pkt[ihl + 1] & 0xFF);
        ports[1] = ((pkt[ihl + 2] & 0xFF) << 8) | (pkt[ihl + 3] & 0xFF);
        
        env->SetIntArrayRegion(result, 0, 2, ports);
    }
    
    env->ReleaseByteArrayElements(packet, pkt, JNI_ABORT);
    return result;
}

/**
 * JNI method registration
 */
static const JNINativeMethod methods[] = {
    {"readPacketNative", "(I[B)I", (void*)readPacket},
    {"writePacketNative", "(I[B)I", (void*)writePacket},
    {"parsePortsNative", "([B)[I", (void*)parsePorts},
};

static int registerNativeMethods(JNIEnv* env, const char* className,
                                JNINativeMethod* methods, int numMethods) {
    jclass clazz = env->FindClass(className);
    if (clazz == nullptr) {
        LOGE("Unable to find class %s", className);
        return JNI_FALSE;
    }
    
    if (env->RegisterNatives(clazz, methods, numMethods) < 0) {
        LOGE("RegisterNatives failed for %s", className);
        return JNI_FALSE;
    }
    
    env->DeleteLocalRef(clazz);
    return JNI_TRUE;
}

JNIEXPORT jint JNICALL JNI_OnLoad(JavaVM* vm, void* reserved) {
    JNIEnv* env = nullptr;
    if (vm->GetEnv((void**)&env, JNI_VERSION_1_4) != JNI_OK) {
        return JNI_ERR;
    }
    
    if (!registerNativeMethods(env,
        "com/android/server/PacketCaptureService",
        (JNINativeMethod*)methods,
        sizeof(methods) / sizeof(methods[0]))) {
        return JNI_ERR;
    }
    
    LOGI("JNI_OnLoad successful");
    return JNI_VERSION_1_4;
}
```

#### Step 3: Native C Library for Packet Processing

**File:** `frameworks/native/libs/pcapture/packet_processor.h`

```c
#ifndef PCAPTURE_PACKET_PROCESSOR_H
#define PCAPTURE_PACKET_PROCESSOR_H

#include <stdint.h>
#include <sys/socket.h>
#include <netinet/in.h>

#ifdef __cplusplus
extern "C" {
#endif

typedef struct {
    uint8_t version;
    uint8_t header_length;
    uint16_t total_length;
    uint16_t identification;
    uint16_t flags_fragment_offset;
    uint8_t ttl;
    uint8_t protocol;
    uint16_t checksum;
    struct in_addr src_addr;
    struct in_addr dst_addr;
} ip_header_t;

typedef struct {
    uint16_t src_port;
    uint16_t dst_port;
    uint32_t seq_number;
    uint32_t ack_number;
    uint8_t data_offset;
    uint8_t flags;
    uint16_t window_size;
    uint16_t checksum;
    uint16_t urgent_pointer;
} tcp_header_t;

typedef struct {
    uint16_t src_port;
    uint16_t dst_port;
    uint16_t length;
    uint16_t checksum;
} udp_header_t;

/**
 * Parse IPv4 header from packet
 */
int parse_ipv4_header(const uint8_t *packet, size_t len, 
                     ip_header_t *header);

/**
 * Parse TCP header from packet
 */
int parse_tcp_header(const uint8_t *packet, size_t len,
                    tcp_header_t *header);

/**
 * Parse UDP header from packet
 */
int parse_udp_header(const uint8_t *packet, size_t len,
                    udp_header_t *header);

/**
 * Generate fake TCP response with emulated sequence numbers
 */
int generate_tcp_response(uint8_t *buffer, size_t len,
                        const ip_header_t *ip_hdr,
                        const tcp_header_t *tcp_hdr,
                        const uint8_t *payload,
                        size_t payload_len);

/**
 * Calculate IP checksum
 */
uint16_t calculate_checksum(const uint8_t *data, size_t len);

#ifdef __cplusplus
}
#endif

#endif  // PCAPTURE_PACKET_PROCESSOR_H
```

#### Step 4: Register Service in SystemServer

**File:** `frameworks/base/services/java/com/android/server/SystemServer.java`

Add to the `startOtherServices()` method:

```java
// Start PacketCaptureService
PacketCaptureService packetCaptureService = 
    new PacketCaptureService(context);
ServiceManager.addService("packet_capture", packetCaptureService);
Log.d(TAG, "Packet Capture Service started");
```

#### Step 5: Create Manager Class for Apps

**File:** `frameworks/base/core/java/android/net/PacketCaptureManager.java`

```java
package android.net;

import android.annotation.SystemApi;
import android.annotation.RequiresPermission;
import android.content.Context;
import android.os.Handler;
import android.os.Looper;
import android.os.RemoteException;

/**
 * Public API for packet capture functionality
 * Requires android.permission.CAPTURE_NETWORK_TRAFFIC
 */
public class PacketCaptureManager {
    private static final String TAG = "PacketCaptureManager";
    
    public static final int DUMP_MODE_NONE = 0;
    public static final int DUMP_MODE_PCAP_FILE = 1;
    public static final int DUMP_MODE_HTTP_SERVER = 2;
    public static final int DUMP_MODE_UDP_EXPORT = 3;
    
    private Context mContext;
    private IPacketCaptureService mService;
    
    public PacketCaptureManager(Context context) {
        mContext = context;
        mService = IPacketCaptureService.Stub.asInterface(
            ServiceManager.getService("packet_capture")
        );
    }
    
    /**
     * Start capturing network traffic
     */
    @RequiresPermission("android.permission.CAPTURE_NETWORK_TRAFFIC")
    public void startCapture(PacketCaptureConfig config) {
        try {
            mService.startCapture(config);
        } catch (RemoteException e) {
            throw e.rethrowAsRuntimeException();
        }
    }
    
    /**
     * Stop capturing network traffic
     */
    @RequiresPermission("android.permission.CAPTURE_NETWORK_TRAFFIC")
    public void stopCapture() {
        try {
            mService.stopCapture();
        } catch (RemoteException e) {
            throw e.rethrowAsRuntimeException();
        }
    }
    
    /**
     * Get captured connections
     */
    @RequiresPermission("android.permission.CAPTURE_NETWORK_TRAFFIC")
    public java.util.List<ConnectionInfo> getConnections() {
        try {
            return mService.getConnections();
        } catch (RemoteException e) {
            throw e.rethrowAsRuntimeException();
        }
    }
    
    /**
     * Export captured traffic as PCAP
     */
    @RequiresPermission("android.permission.CAPTURE_NETWORK_TRAFFIC")
    public void exportPcap(String filePath) {
        try {
            mService.exportPcap(filePath);
        } catch (RemoteException e) {
            throw e.rethrowAsRuntimeException();
        }
    }
}
```

#### Step 6: Build Integration

**File:** `frameworks/base/services/core/Android.bp`

```python
// Existing android service library
filegroup {
    name: "services.core",
    srcs: [
        "java/com/android/server/**/*.java",
        "java/com/android/server/PacketCaptureService.java",  // Add this
        // ... other sources
    ],
}

// JNI library
cc_library_shared {
    name: "libandroid_servers",
    srcs: [
        "jni/com_android_server_PacketCaptureService.cpp",  // Add this
        // ... other JNI sources
    ],
    header_libs: [
        "libpcapture_headers",
    ],
}
```

**File:** `frameworks/native/libs/pcapture/Android.bp`

```python
cc_library {
    name: "libpcapture",
    srcs: [
        "packet_processor.c",
        "l4_proxy.c",
        "traffic_analyzer.c",
    ],
    export_include_dirs: ["include"],
    cflags: ["-O3", "-Wall", "-Wextra"],
}

cc_library_headers {
    name: "libpcapture_headers",
    export_include_dirs: ["include"],
}
```

### 11.2 Alternative: Minimal App-Based Implementation

If full AOSP integration is not possible, implement as a specialized system app:

**File:** `app/src/main/java/com/android/systemcapture/TrafficCaptureService.java`

```java
public class TrafficCaptureService extends VpnService {
    
    @Override
    public int onStartCommand(Intent intent, int flags, int startId) {
        startCapture();
        return START_STICKY;
    }
    
    private void startCapture() {
        new Thread(() -> {
            try {
                // Create VPN interface
                ParcelFileDescriptor fd = new Builder()
                    .addAddress("192.0.2.1", 24)
                    .addRoute("0.0.0.0", 0)
                    .establish();
                
                // Process packets
                byte[] packet = new byte[32768];
                FileInputStream in = new FileInputStream(fd.getFileDescriptor());
                
                while (true) {
                    int read = in.read(packet);
                    if (read > 0) {
                        processPacket(packet, read);
                    }
                }
                
            } catch (IOException e) {
                Log.e("TrafficCapture", "Error", e);
            }
        }).start();
    }
    
    private void processPacket(byte[] packet, int length) {
        // Parse and analyze packet
        // Log connection
        // Export to PCAP
    }
}
```

### 11.3 Building PCAPdroid from Source

**Prerequisites:**
```bash
# Install dependencies
sudo apt-get install android-sdk android-ndk

# Clone repository
git clone https://github.com/emanuele-f/PCAPdroid.git
cd PCAPdroid
git submodule update --init
```

**Build Steps:**
```bash
# 1. Open in Android Studio
# 2. SDK version: API 24 (minimum)
# 3. NDK version: 21.3.6528147 (recommended)
# 4. Build type: Release or Debug

# 5. Build via command line
./gradlew assembleRelease

# 6. Output APK
# app/build/outputs/apk/release/app-release.apk
```

### 11.4 Testing Framework Integration

**Unit Tests:**

```java
public class PacketCaptureServiceTest {
    @Test
    public void testPacketParsing() {
        byte[] packet = createTestPacket(
            "192.168.1.100",
            "8.8.8.8",
            54321,
            443,
            6  // TCP
        );
        
        PacketInfo info = mService.parsePacket(packet, packet.length);
        
        assertEquals("192.168.1.100", info.srcIp);
        assertEquals("8.8.8.8", info.dstIp);
        assertEquals(54321, info.srcPort);
        assertEquals(443, info.dstPort);
        assertEquals("TCP", info.protocol);
    }
    
    @Test
    public void testConnectionTracking() {
        mService.startCapture(new PacketCaptureConfig());
        
        // Simulate packets
        PacketInfo info1 = createPacketInfo("192.168.1.100", "8.8.8.8", 54321, 443, "TCP");
        mService.trackConnection(info1);
        
        // Verify tracking
        assertTrue(mService.getConnections().size() > 0);
        
        mService.stopCapture();
    }
}
```

**Integration Tests:**

```java
public class PacketCaptureIntegrationTest {
    @Test
    public void testEndToEndCapture() throws Exception {
        mService.startCapture(defaultConfig);
        
        // Trigger network activity
        makeHttpRequest("https://example.com");
        
        // Wait for capture
        Thread.sleep(2000);
        
        // Verify PCAP export
        mService.exportPcap("/sdcard/test.pcap");
        assertTrue(new File("/sdcard/test.pcap").exists());
        
        mService.stopCapture();
    }
}
```

---

## Conclusion

PCAPdroid represents a sophisticated approach to non-root network packet capture on Android devices through:

1. **Clever VPN API Usage:** Leverages `VpnService` without modifying the system
2. **L4 Proxy Architecture:** Reconstructs TCP/UDP connections transparently
3. **Deep Packet Inspection:** Integrated nDPI for protocol analysis
4. **TLS Interception:** MITM proxy support for HTTPS analysis
5. **Flexible Export:** Multiple dump modes for various analysis scenarios

**Integration at AOSP level provides:**
- System-level traffic monitoring
- Privileged access to capture mechanisms
- Root-mode capabilities via framework service
- Enhanced performance and accuracy
- API for system apps to leverage packet capture

This implementation guide provides a comprehensive pathway for integrating similar functionality into custom AOSP builds for enterprise security applications, compliance monitoring, and advanced mobile device management scenarios.

---

## References

- **PCAPdroid GitHub:** https://github.com/emanuele-f/PCAPdroid
- **Android VpnService:** https://developer.android.com/reference/android/net/VpnService
- **nDPI Project:** https://www.ntop.org/products/deep-packet-inspection/ndpi/
- **mitmproxy:** https://mitmproxy.org/
- **PCAP Format:** https://wiki.wireshark.org/Development/LibpcapFileFormat
- **RFC 3550 (RTP):** https://tools.ietf.org/html/rfc3550
- **Android NDK Development:** https://developer.android.com/ndk
- **AOSP Architecture:** https://source.android.com/

---

**Document Version:** 1.0  
**Last Updated:** January 2026  
**Classification:** Technical Reference
