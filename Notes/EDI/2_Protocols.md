# EDI Communication Protocols

## Table of Contents
1. [Part 1: What is a Protocol? ](#part-1-what-is-a-protocol)
2. [Part 2: Basic Building Blocks (Ports, Encryption, Keys & Certificates)](#part-2-basic-building-blocks-ports-encryption-keys--certificates)
3. [Part 3: AS2 — The King of EDI Protocols](#part-3-as2--the-king-of-edi-protocols)
4. [Part 4: SFTP & FTPS — The Secure "Drop-in-a-Folder" Protocols](#part-4-sftp--ftps--the-secure-drop-in-a-folder-protocols)
5. [Part 5: AS3 & AS4 — The Siblings of AS2](#part-5-as3--as4--the-siblings-of-as2)
6. [Part 6: SOAP, REST APIs & HTTPS (Web Service Protocols)](#part-6-soap-rest-apis--https-web-service-protocols)
7. [Part 7: VANs, OFTP2 & Peppol (Special Networks & Industry Protocols)](#part-7-vans-oftp2--peppol-special-networks--industry-protocols)
8. [Part 8: Side-by-Side Comparison (Which Protocol Should You Pick?)](#part-8-side-by-side-comparison-which-protocol-should-you-pick)
9. [Part 9: Hands-On Practice — How MIC & MDN Receipts Work in Python](#part-9-hands-on-practice--how-mic--mdn-receipts-work-in-python)
10. [Part 10: Top Protocol Mistakes & Onboarding Checklist](#part-10-top-protocol-mistakes--onboarding-checklist)

---

## Part 1: What is a Protocol? 

### Simple Meaning
A **protocol** is simply **an agreed set of rules for how two computers send and receive data over a network**.

Think of driving on a road:
* **Traffic rules** (stop at red, drive on the left/right, use blinkers) make sure cars don't crash.
* **Network protocols** (how to say hello, how to lock data, which door to knock on, how to say "I got it!") make sure files don't get lost, stolen, or scrambled on the internet.

### Mode of Transmission vs. Protocol (Quick Reminder)
Never mix these two up:
* **Mode of Transmission = The Route / Relationship:**
  * **Direct (Point-to-Point):** Company A connects straight to Company B.
  * **VAN (Value-Added Network):** Company A drops mail at a third-party Post Office, and Company B picks it up.
* **Protocol = The Vehicle & Safety Rules:**
  * **AS2, AS3, AS4, SFTP, FTPS, SOAP:** The actual software tools moving the file safely over the wire—used in **both** Direct EDI and VAN connections!

### Remember the Two Separate "Wrappings"
1. **Inside the file (Data Envelope):** `ISA...IEA` (ANSI X12) or `UNB...UNZ` (EDIFACT). **This stays 100% the same** no matter which protocol you use.
2. **Outside the file (Network / Protocol Wrapper):** Security locks, HTTP headers, or SSH tunnels added by the protocol while the file travels across the internet, then removed as soon as it arrives.

---

## Part 2: Basic Building Blocks (Ports, Encryption, Keys & Certificates)

Before learning AS2 or SFTP, you only need **4 simple internet concepts** explained in plain English:

### 1. IP Address & Port Numbers (Building Address & Apartment Door)
* **IP Address / Domain Name** *(e.g., `edi.dsv.com` or `203.0.113.10`)* = The **street address** of the company's computer.
* **Port Number** = The specific **door number** on that computer waiting for a specific protocol:
  * **Port `80`**: Plain HTTP (unlocked web traffic — unsafe!)
  * **Port `443`**: Secure HTTPS / **AS2** / **AS4** / **REST**
  * **Port `21`**: Old FTP (unlocked — unsafe!)
  * **Port `22`**: **SFTP** (Secure SSH File Transfer)
  * **Port `990`**: **FTPS** (Implicit FTP over SSL/TLS)

### 2. Encryption (Locking the Box)
If you send an EDI Purchase Order over the internet in plain text, any hacker on the network can read your prices, customer addresses, and bank details.
* **Encryption** scrambles your file into unreadable gibberish (`x9#kP2!m...`) while it travels, and only the receiver can unscramble it back into readable EDI.

### 3. Public Key vs. Private Key (The Padlock & Key Analogy)
Modern EDI protocols (AS2, SFTP, FTPS) use **Asymmetric Encryption (Key Pairs)**. Imagine a special padlock:
* **Public Key (Inside a Digital Certificate `.cer` / `.pem`):** Think of this as an **open padlock** you hand out freely to all your business partners. Anyone can use your Public Key to **lock** a message meant for you.
* **Private Key (Kept Secret on Your Server):** Think of this as the **only metal key** that can **unlock** that padlock. You **never** share your Private Key with anyone!

```
ABC Electronics wants to send a secret 204 file to DSV:
1. ABC locks (encrypts) the file using DSV's PUBLIC Certificate.
2. Once locked, even ABC cannot open it anymore!
3. The locked file travels safely over the internet.
4. Only DSV has DSV's PRIVATE Key, so only DSV can unlock and read it.
```

### 4. Digital Signature (The Tamper-Proof Wax Seal)
Encryption hides the data, while a **Digital Signature** proves **who sent it** and **that nobody changed a single character on the way**:
* ABC signs the file using **ABC's Private Key**.
* DSV checks that signature using **ABC's Public Certificate**.
* If even one number (`100` changed to `999`) was altered by a hacker in the middle, the signature check fails immediately!

---

## Part 3: AS2 — The King of EDI Protocols

**AS2** stands for **Applicability Statement 2**. Created in 2002, it is the **#1 enterprise standard** used by Walmart, Amazon, Target, and major logistics giants like **DSV**.

### Why Do Big Companies Love AS2?
1. **Runs over HTTPS (Port 443):** Easy for company firewalls because websites already use HTTPS.
2. **Double Security (TLS + S/MIME):** Not only is the internet pipe encrypted (HTTPS), the file itself is locked and signed inside an **S/MIME** package. Even if the file sits on a disk before being opened, it stays encrypted.
3. **Instant Legal Proof of Delivery (MDN):** The moment DSV receives the file, DSV's server calculates a cryptographic fingerprint (called a **MIC**) and sends back a signed receipt called an **MDN**.

### What are MIC and MDN? (In Simple Words)
* **MIC (Message Integrity Check):** A unique digital fingerprint (hash like SHA-256) calculated from the exact bytes of your EDI file. Change one space or letter, and the fingerprint changes completely.
* **MDN (Message Disposition Notification):** An automatic electronic courier slip sent back by the receiver saying: *"I received your exact file, unlocked it, verified your signature, and its fingerprint (MIC) matched!"*
  * This creates **Non-Repudiation**: DSV can never claim *"We didn't get your 204 Load Tender"* because ABC has DSV's digitally signed MDN receipt proving delivery!

### Synchronous vs. Asynchronous MDN
* **Synchronous MDN (Wait on the phone):** ABC sends the file over HTTPS and **keeps the connection open** for a few seconds until DSV immediately replies with the MDN on that same connection. *(Most common!)*
* **Asynchronous MDN (Call me back later):** ABC sends the file and hangs up. DSV processes it, then opens a *new* HTTPS connection back to ABC a few seconds later to deliver the MDN. *(Good for huge files that take time to decrypt.)*

### Step-by-Step AS2 Flow
```mermaid
sequenceDiagram
    autonumber
    participant ABC as ABC Electronics (AS2 Server)
    participant DSV as DSV Logistics (AS2 Server)

    Note over ABC: 1. Compress EDI 204 file (optional)<br>2. Sign with ABC Private Key<br>3. Encrypt with DSV Public Certificate<br>4. Calculate MIC fingerprint
    ABC->>DSV: HTTPS POST (S/MIME Encrypted Payload + AS2 Headers)
    Note over DSV: 5. Decrypt with DSV Private Key<br>6. Verify signature with ABC Public Cert<br>7. Re-calculate MIC fingerprint
    DSV-->>ABC: Signed MDN Receipt ("Received cleanly! MIC = xyz123")
    Note over ABC: 8. ABC verifies MIC matches & saves MDN as legal proof
```

### What Do Real AS2 Headers Look Like?
When AS2 sends a file over HTTP/HTTPS, it attaches special labels at the top:

```http
POST /as2/inbound HTTP/1.1
Host: edi.dsv.com
AS2-Version: 1.2
AS2-From: ABCELEC_AS2
AS2-To: DSV_LOGISTICS_AS2
Message-ID: <20260526093001.10001@abcelec.com>
Subject: EDI 204 Load Tender
Disposition-Notification-To: edi-admin@abcelec.com
Disposition-Notification-Options: signed-receipt-protocol=optional, pkcs7-signature; signed-receipt-micalg=optional, sha-256
Content-Type: application/pkcs7-mime; smime-type=enveloped-data; name="smime.p7m"
```
* **`AS2-From` / `AS2-To`**: The exact AS2 station IDs agreed upon by both companies (note: these can differ from `ISA06`/`ISA08` inside the file!).
* **`Message-ID`**: A unique tracking ID for this specific transmission.
* **`Disposition-Notification-Options`**: Tells DSV *"Please send back a signed MDN receipt using SHA-256!"*
* **`Content-Type: application/pkcs7-mime`**: Means the body is encrypted S/MIME data (`smime.p7m`), not readable plain text.

---

## Part 4: SFTP & FTPS — The Secure "Drop-in-a-Folder" Protocols

Before AS2 became popular, companies used **FTP** (File Transfer Protocol) to upload files into folders on another computer. **Old FTP is completely unsafe** because passwords and files travel in plain text!

So companies upgraded to two secure versions: **SFTP** and **FTPS**. (Their names look similar, but under the hood they are completely different technologies!)

### 1. SFTP (SSH File Transfer Protocol)
* **How it works:** Runs over **SSH** (Secure Shell — the same secure tunnel engineers use to log into Linux servers).
* **Port:** Only **1 port: Port `22`**. Very firewall-friendly!
* **Login methods:** Username + Password, OR **SSH Key Pair** (Private/Public key — much safer!).
* **How EDI uses it:**
  * DSV creates folders on its SFTP server:
    * `/inbound/` (ABC drops `204` files here)
    * `/outbound/` (ABC picks up `214` tracking and `210` invoice files from here)
  * Every 5 or 15 minutes, a scheduled job checks the folder and picks up new files.

### 2. FTPS (FTP over SSL/TLS)
* **How it works:** Old FTP wrapped inside an **SSL/TLS encryption layer** (the same certificates used by HTTPS websites).
* **Ports:** Port `21` (Explicit FTPS) or Port `990` (Implicit FTPS) **PLUS** a wide range of extra "Passive Data Ports" (e.g., `50000–51000`) to actually move file bytes!
* **Why IT teams sometimes dislike FTPS:** Opening hundreds of extra Passive Data Ports in a corporate firewall is messy compared to SFTP's single Port `22`.

### SFTP / FTPS vs. AS2: The Big Differences
| Feature | AS2 | SFTP / FTPS |
| :--- | :--- | :--- |
| **Delivery Style** | **Real-Time Push** (Instant delivery) | **Folder / Batch Polling** (Checked every few minutes) |
| **Built-in Legal Receipt?** | **Yes (Signed MDN)** | **No** (You rely on EDI `997` later) |
| **File Encryption at Rest?** | **Yes** (Payload stays S/MIME encrypted until opened) | **No** (Encrypted in transit, sits as plain text in folder) |
| **Setup Complexity** | Medium–High (Certificates + HTTPS server) | Easy (Username/SSH key + folder) |

> [!TIP]
> **The SFTP `.tmp` File Trick (Very Important in Practice!):**
> If ABC uploads a big 10 MB EDI file via SFTP, and DSV's poller tries to read it *while it is still only 50% uploaded*, DSV will get a broken half-file!
> **Solution:** Upload the file first as `order_123.tmp`, and once 100% uploaded, instantly rename it to `order_123.edi`. The receiver's system is configured to only pick up `.edi` files!

---

## Part 5: AS3 & AS4 — The Siblings of AS2

### 1. AS3 (Applicability Statement 3)
* **What is it?** Exactly the same strong security as AS2 (**S/MIME encryption + digital signatures + signed MDN receipts**), except instead of traveling over HTTPS, it travels over **FTP / SFTP / FTPS**.
* **When is it used?** Used in banking or industries with strict network rules where opening an inbound HTTPS web server for AS2 isn't allowed, so they drop encrypted AS3 packages onto a file server instead.

### 2. AS4 (Applicability Statement 4)
* **What is it?** The newer, modernized sibling of AS2 created by **OASIS** (2013). Instead of plain HTTP POST + S/MIME, AS4 uses **SOAP Web Services** with **WS-Security** (XML security standards).
* **Special superpowers of AS4:**
  1. **Built-in Pull Mode:** In AS2, the receiver *must* keep a server running 24/7 with a public IP address to receive pushed files. In AS4, a small company behind a firewall can reach out and *"Pull"* (download) waiting messages safely!
  2. **Payload Agnostic:** Can carry ANSI X12, EDIFACT, XML, JSON, or PDFs inside compressed MIME attachments.
  3. **Where it's big:** Heavily mandated across Europe (**Peppol e-Invoicing**, European energy grids, and government B2B networks).

---

## Part 6: SOAP, REST APIs & HTTPS (Web Service Protocols)

Modern logistics and retail companies increasingly combine classic EDI files with web APIs.

### 1. HTTPS (Hypertext Transfer Protocol Secure)
* **Port `443`**. Encrypts traffic between client and server using TLS.
* Basic HTTPS alone just protects the network tunnel—unlike AS2, plain HTTPS does **not** automatically give you S/MIME payload encryption or standardized MDNs.

### 2. SOAP (Simple Object Access Protocol)
* An enterprise XML messaging protocol sent over HTTPS.
* Every SOAP message wraps the payload in an XML `<Envelope>`, `<Header>` (for security tokens/routing), and `<Body>` (the actual EDI/XML data).

**Simple Example of a SOAP Envelope Carrying EDI:**
```xml
<soap:Envelope xmlns:soap="http://www.w3.org/2003/05/soap-envelope">
  <soap:Header>
    <PartnerID>ABCELEC</PartnerID>
  </soap:Header>
  <soap:Body>
    <SubmitEDI>
      <Standard>X12</Standard>
      <Payload>ISA*00*...~GS*SM*...~ST*204*0001~...~IEA*1*000010001~</Payload>
    </SubmitEDI>
  </soap:Body>
</soap:Envelope>
```

### 3. REST APIs & Webhooks (Modern API-to-EDI)
* **How it works:** Instead of waiting for batch EDI files, systems send lightweight **JSON** over HTTPS (`POST /api/v1/shipments`).
* **Real-life bridge:** Many modern logistics platforms (like Uber Freight, Flexport, or modern API gateways) accept a **REST JSON** call from a customer's app and **automatically convert it into an ANSI X12 `204` or `214`** for older carriers—or vice versa!

---

## Part 7: VANs, OFTP2 & Peppol (Special Networks & Industry Protocols)

### 1. How Protocols Work Inside a VAN (Multi-Protocol Bridging)
One huge benefit of a **VAN (Value-Added Network)** is **Protocol Translation**. Two companies don't even have to use the same protocol!
```
ABC Electronics ──[ Uses SFTP ]──► [ VAN Mailbox Hub ] ──[ Sends via AS2 ]──► DSV Logistics
```
* ABC uploads its `204` file to the VAN using simple **SFTP**.
* The VAN stores it in DSV's mailbox and pushes it to DSV using **AS2** (or holds it until DSV connects).

### 2. OFTP2 (ODETTE File Transfer Protocol 2)
* **Where used:** The **European Automotive Industry** (Volkswagen, BMW, Mercedes, Bosch).
* **Why it exists:** Built specifically for huge CAD engineering files and automotive Just-In-Time EDI messages over TCP/IP + TLS (Ports `6619` / `3305`).
* **Key feature:** Supports **EERP (End-to-End Response)**—its own built-in signed delivery receipt similar to AS2's MDN—plus file restart/resume if a huge transfer drops halfway.

### 3. Peppol (The 4-Corner Network Model)
* **Where used:** Europe, Singapore, Australia, Japan, and global government e-invoicing.
* **How it works:** Instead of connecting directly to 1,000 buyers, you connect to one certified **Peppol Access Point** using **AS4**. Your Access Point looks up the buyer's Access Point in a central directory and delivers the standardized XML invoice over **Peppol AS4**.

---

## Part 8: Side-by-Side Comparison (Which Protocol Should You Pick?)

| Protocol | Port(s) | Delivery Style | Security Method | Built-in Receipt? | Best Used For |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **AS2** | `443` (HTTPS) | Real-Time Push | HTTPS + S/MIME Certs | **Yes (MDN)** | Big retail & logistics (Walmart, Amazon, DSV) |
| **AS3** | `21` / `990` / `22` | Batch Push/Pull | FTP/SFTP + S/MIME | **Yes (MDN)** | Banking & strict firewall setups |
| **AS4** | `443` (HTTPS) | Push or Pull | SOAP + WS-Security | **Yes (AS4 Receipt)** | European Peppol, energy, modern cloud B2B |
| **SFTP** | `22` | Batch Folder | SSH Tunnel + Keys | **No** (Use `997`) | Most common simple setup, legacy ERPs, VANs |
| **FTPS** | `21` / `990` + Passive | Batch Folder | SSL/TLS Certs | **No** (Use `997`) | Older Windows/mainframe integrations |
| **OFTP2** | `6619` (TLS) | Real-Time / Resume | TLS + File Encryption | **Yes (EERP)** | European automotive (ODETTE) |
| **SOAP / REST** | `443` (HTTPS) | Real-Time API | TLS + OAuth / Tokens | **HTTP Status / JSON** | Modern SaaS apps & middleware bridges |

---

## Part 9: Hands-On Practice — How MIC & MDN Receipts Work in Python

To understand what happens inside an **AS2** (or **AS4**) server when it verifies a file and generates an **MDN receipt**, run this simple Python example. It demonstrates:
1. Computing a **MIC (SHA-256 fingerprint)** of a `204` EDI file.
2. Signing the receipt with a shared secret (HMAC) so nobody can fake it.
3. Showing how changing even **1 character** in transit breaks verification immediately.

```python
"""
Simple Simulation of AS2 MIC Fingerprint & MDN Delivery Receipt Verification
"""

import hashlib
import hmac

def calculate_mic(edi_bytes: bytes) -> str:
    """Create a unique SHA-256 fingerprint (MIC) for the exact EDI bytes."""
    return hashlib.sha256(edi_bytes).hexdigest()

def create_signed_mdn(mic: str, message_id: str, receiver_secret: bytes) -> dict:
    """Receiver builds an MDN receipt and signs it so it cannot be forged."""
    receipt_text = f"Disposition: automatic-action/MDN-sent-automatically; processed|MIC:{mic}|ID:{message_id}"
    signature = hmac.new(receiver_secret, receipt_text.encode("utf-8"), hashlib.sha256).hexdigest()
    return {
        "message_id": message_id,
        "returned_mic": mic,
        "receipt": receipt_text,
        "signature": signature,
    }

def verify_mdn(original_edi: bytes, mdn: dict, receiver_secret: bytes) -> bool:
    """Sender checks that: (1) MDN signature is genuine, (2) MIC matches the file sent."""
    expected_sig = hmac.new(
        receiver_secret, mdn["receipt"].encode("utf-8"), hashlib.sha256
    ).hexdigest()
    if not hmac.compare_digest(expected_sig, mdn["signature"]):
        return False

    original_mic = calculate_mic(original_edi)
    return hmac.compare_digest(original_mic, mdn["returned_mic"])


if __name__ == "__main__":
    # Shared signing secret representing receiver's certificate check in this demo
    dsv_signing_secret = b"dsv-demo-signing-key"
    msg_id = "<20260526093001.10001@abcelec.com>"

    edi_204 = b"ISA*00*          *00*          *ZZ*ABCELEC        *ZZ*DSVLOGISTICS   *260526*0930*U*00401*000010001*0*P*:~ST*204*0001~SE*2*0001~IEA*1*000010001~"

    # 1. Sender computes MIC before sending
    sender_mic = calculate_mic(edi_204)
    print("Sender MIC:  ", sender_mic)

    # 2. Receiver gets the exact file, computes MIC, and sends back signed MDN
    receiver_mic = calculate_mic(edi_204)
    mdn_receipt = create_signed_mdn(receiver_mic, msg_id, dsv_signing_secret)
    print("MDN Verified (Clean Transfer):", verify_mdn(edi_204, mdn_receipt, dsv_signing_secret))

    # 3. What if 1 digit was altered in transit ('0001' -> '0002')?
    tampered_edi = edi_204.replace(b"ST*204*0001~", b"ST*204*0002~")
    tampered_mic = calculate_mic(tampered_edi)
    bad_mdn = create_signed_mdn(tampered_mic, msg_id, dsv_signing_secret)
    print("MDN Verified (Tampered File): ", verify_mdn(edi_204, bad_mdn, dsv_signing_secret))
```

### What You Just Saw in Action:
* On a clean transfer, `sender_mic == receiver_mic`, so `verify_mdn(...)` returns **`True`**—the sender now has cryptographic proof that DSV received the exact file!
* If even a single digit changes (`0001` $\rightarrow$ `0002`), the MIC changes completely and `verify_mdn(...)` returns **`False`**, immediately catching the corrupted or tampered file!

---

## Part 10: Top Protocol Mistakes & Onboarding Checklist

### Top 6 Real-World Protocol Headaches
1. **Expired Certificates (The #1 Outage Cause):** SSL/TLS and AS2 S/MIME certificates expire every 1–2 years. If a partner forgets to swap in the new `.cer` file before midnight on expiration day, **all EDI traffic stops dead immediately!**
2. **Firewall Port Blocks:** Trying to connect to an AS2 URL or SFTP server without whitelisting your company's static public IP address on the partner's firewall.
3. **FTPS Passive Port Failures:** Logging into FTPS works on Port `21`, but directory listings or uploads hang forever because the firewall blocked the high Passive Data Ports (`50000–51000`).
4. **Reading Half-Uploaded SFTP Files:** Picking up a file from `/inbound/` before the sender finishes writing it. Always use `.tmp` $\rightarrow$ `.edi` atomic renaming!
5. **Mismatched `AS2-From` / `AS2-To` IDs:** AS2 station IDs are case-sensitive (`DSV_PROD` $\neq$ `dsv_prod`). A single wrong letter triggers an immediate HTTP `400` or MDN error.
6. **Unsigned MDN Mistakes:** Expecting a *signed* SHA-256 MDN when the partner's server is configured to send an *unsigned* MDN—causing your AS2 gateway to flag every valid delivery as failed.

### Protocol Onboarding Sheet (What Two Companies Exchange Before Testing)

#### If Setting Up **AS2**:
- [ ] **AS2 Station IDs** (`AS2-From` and `AS2-To`)
- [ ] **AS2 Endpoint URL** (e.g., `https://as2.partner.com:443/receive`) & Whitelisted Public IPs
- [ ] **Public Security Certificates** (`.cer` / `.pem` — *never* share Private Keys!)
- [ ] **Encryption & Signing Algorithms** (e.g., `AES-256` encryption + `SHA-256` signature)
- [ ] **MDN Preference** (Synchronous vs. Asynchronous, Signed vs. Unsigned)

#### If Setting Up **SFTP**:
- [ ] **Host / IP Address** & Port (`22`)
- [ ] **Username** & **SSH Public Key** (preferred over password)
- [ ] **Exact Folder Paths** (`/inbound/`, `/outbound/`)
- [ ] **Polling Schedule** (e.g., every 5 mins) & **File Naming / `.tmp` Rename Rule**
