

**Session topic:** Understanding Servers, Clients, Windows Server and Windows Client Operating Systems.

The session will start from absolute basics: what a server is, why organizations use servers, how clients communicate with servers, and how Windows computers work in an office network.

The focus will be on real-world IT company scenarios, practical demonstrations and interview preparation for fresher roles such as:

- IT Support Engineer
- Desktop Support Engineer
- Service Desk Analyst
- Technical Support Engineer
- System Administrator Trainee
- IT Helpdesk Executive

## **1. Session objectives**

By the end of the two-hour session, students should be able to:

1. Explain what a server is in simple terms.
2. Identify where servers are used in organizations.
3. Understand different types of servers.
4. Explain what a client computer is.
5. Understand Windows Server vs Windows Client.
6. Understand how clients communicate with servers.
7. Identify common server-related services.
8. Perform basic networking and client troubleshooting.
9. Answer common beginner-level IT interview questions.



# **PART 1 – Understanding Servers**

## **00–10 Minutes: What is a Server?**

[Is SpaceX Stock a Buy at a $2.5 Trillion Valuation? | The Motley Fool](https://images.openai.com/static-rsc-4/cUGGKweo6Pl5fEadU-d4uJI7GW8TSQF_2MPGytvji8mPAPpJjyFZdVYU71-KcOSXbpqVauqX_j-_hVh_SWWNREGAIQ9wEJHsXQFRnC36YLFrAlnNjaHR1YHbHp9lNYEmIV6VxqmxKZw80w4MRcUGqCsMh38SnT8f6UGowyRBn1Y?purpose=inline)

[fool.com](https://www.fool.com/investing/2026/06/22/spacex-ipo-is-the-stock-worth-buying/?utm_source=chatgpt.com)

### **1.1 Definition**

A **server is a computer or software system that provides services, resources, or data to other computers called clients over a network.**

In simple words:

A server is a computer that provides something, and other computers request and use that service.

### **1.2 Understand with a real-world example**

Imagine a college with 500 students.

The college has:

- 50 computers in the computer lab.
- 10 computers in the office.
- 5 computers in the accounts department.

Instead of storing student records separately on every computer, the college maintains a central server.

The server stores:

- Student information.
- Attendance records.
- Examination results.
- College documents.

When a student or employee needs information, their computer requests it from the server.

[What is Network Architecture? Types, Models, FAQs](https://images.openai.com/static-rsc-4/b0_kHtgioXvZb-k9dyGwAY5P_gu7XRx0gpLSCYoroDID0lZTUFWxMEYZ_kS886asfH1xX6TS__YUlRu4UDw691RiVSitLMZS7Z98yIXzbbdPRVui9G7yYgYgT-0f9bWWctGGJkGHqL4l3gXed3iljzpHmxPdZRm19cWWYRZUrjU?purpose=inline)

[unstop.com](https://unstop.com/blog/what-is-network-architecture?utm_source=chatgpt.com)

### **1.3 How does it work?**

1. Client sends a request.
2. Server receives the request.
3. Server processes the request.
4. Server sends the response.
5. Client displays the result.

**Example:**

You open a college website.

- Your computer = Client.
- College web server = Server.
- Website information = Response.

### **Ask students**

"If 100 students want to access the same college website, do we need 100 separate web servers?"

Expected answer: No. A web server can handle requests from many clients, depending on its capacity and configuration.

## **10–20 Minutes: Where Are Servers Used?**

Explain that servers are used in almost every industry.

[Achieve Cyber Essentials | OCM Communications](https://images.openai.com/static-rsc-4/-luzVovjotrUYESY3nPWwIv9xr24T0lZkdBkNSz0h6Nepkf4YRimXufKZ6_dTKgAVKCehCDIDPhSz7_LuXe3PeGcOTCl5aD_T-_6Kde1MXbI7ODjU_YihWbU5EYiXnEHE7XkTk5e02UqaipGn-iatVNel3D7Nvb2_xTUyg8OiEw?purpose=inline)

**1. Corporate Offices**

Used to manage employees, login accounts, company documents and permissions.

Example: Employees log in using their company credentials.

[#akbankteknolojininfarkı | Akbank Teknoloji](https://images.openai.com/static-rsc-4/-Ya-hF33Bo25WEkPXjZCaN4S-gltr2a75Cau2Q7kGHdoMsYcNjZTALcC10VyiZIcRIwHIweZ83SqWRAMH8eGdZhYSLPUdeS9-AU5sRsMHLokV0H2g5lECFecWQ9eO8_Wk7JC9zQSMIUDbqCuc20yisVf11R2kNJlbsDnPXfHGPk?purpose=inline)

**2. Banking**

Used for banking applications, transactions, customer information and databases.

Example: Checking your bank account balance through an application.

[Take a look at this case study and see how Michel Perret Hospital Center built an extremely responsive and efficient IT architecture, improving team productivity and system security with two Synology… | Synology](https://images.openai.com/static-rsc-4/Pzjckqgx9v_LC8ZbZXNp2o-IHAHKp5eTKTbc88TOD2XBPXwKr6VtTu7SG9vD8a9pHof1c-zkBipnA_B8Li_BCqn9AYgynGndFl6KMn-WXJdbE0dkfypfNNwTQd1Jum-x6vxkqJOINeEhSCmyxiOP3WP3IcY8wyftVN_D8OLCYUE?purpose=inline)

**3. Hospitals**

Used for patient records, appointments, reports and billing.

Example: A doctor accesses a patient's medical records from a workstation.

[Computer Lab Hours and Locations – Aurora University](https://images.openai.com/static-rsc-4/LduwvO1f7izYI8TOZ41yDALMwLqhL37JzA1aARPPNhYvNWpmJvwz1Clsakuho-L3RkIvCGcBHmXj7bMRxU9lpAvnE1j67TJM_m_fXFcfKzh82XHDKKd7uI0MUXd5AkaHWUsfJSZ54czmyn82YjUfWgfFIGRRZ4JotCWc4J6jBRM?purpose=inline)

**4. Educational Institutions**

Used for student databases, attendance, online exams and learning platforms.

Example: Students access examination results through a portal.

[Logística para E-commerce: Guia Completo de Frete, Fulfillment e Gestão de Estoque em 2025 | Blog Ecom360](https://images.openai.com/static-rsc-4/CJXGpnNfAKyae12ouI6c6WCPbb9rSOg1Bh4xODUBIBVRz51RaWRYUk6kNr5a402i_kvyU8zwV8NltLkxWxvH1V4QxV7FaRrvrGxnOpkrHXXvtc80njOLgco4paSBuvsq-EMcPh2ccHbtxS8uLVbJlG4hMlQRpRdpDY2pQeB0mKg?purpose=inline)

**5. E-commerce Companies**

Used for product information, orders, payments and customer accounts.

Example: Shopping on Amazon.

### **Important teaching point**

Servers are not always physical machines.

A server can be:

- A physical computer.
- A virtual machine.
- A cloud-based computing instance.
- A software application providing a service.

## **20–30 Minutes: Types of Servers**

Explain these six important server types.

[10.2. Introduction to Web Servers & IIS — Microsoft Azure  documentation](https://images.openai.com/static-rsc-4/L5Z4ffFUFjaAL6OPhMnu4yyakjtbT2PIF0z_eVjMeSOyIyxrRh_G1DofMKqd_FnOoHP1cmpcc1vbVWR6qZZb8j5rFfQvqNmaMVfd84oInrcclvfwkajfiMC-nxPpAEVHiO5fT8OFDKjkL1w1TkUBNrkRHDt9eFUIo1cA8lH-K90?purpose=inline)

**1. Web Server**

Hosts websites and delivers web pages to browsers.

Example: IIS, Apache, Nginx.

When you open a website, your browser communicates with a web server.

[Server Room](https://images.openai.com/static-rsc-4/2ys2gnGPJcsM6taygCSdyvX2hxqbTaJMY8OQCHPYQfHsU5bmkB8UR3MM2UrLnr96SBWX2pMV-corqm-q1sYBtOCEA0VidGKBgFsqPHl1DJZVKKH9zbd1W93X1qXTObyozhuXQajWLY-FYWRPEfqVL5xuRghfTr8Cipqn8XxrqMLCG8AZH58dH5MNUdXDyGNZ?purpose=inline)

**2. Database Server**

Stores, organizes and provides access to data.

Example: Microsoft SQL Server, MySQL.

A banking application retrieves customer account information from a database server.

[TenMinuteTutor - File servers](https://images.openai.com/static-rsc-4/S--zYN_ai4BkluESTZWxtbbtnO8FXmKQm99VG79o1_rfvpzZGUVU1sUsKwyL4JXnq66jZ_PG2VQmXe2oKO_Yvq6uQTMblC_34SgJfdOIhwblDfwTAVO5BPd_JD9AFFLNV6Kw2UJf_Xn-4v7Igshu2XxoWvEOBK7jr6wtDyhm_Ew?purpose=inline)

**3. File Server**

Stores files centrally and provides shared access.

Example: Company employees access a shared folder containing HR documents.

[Active Directory Fundamentals for Cybersecurity: The Foundation You Need Before Learning AD Attacks | by Umang Mishra | Jun, 2026 | Medium](https://images.openai.com/static-rsc-4/y-aDhxdQCimpEsfG3oes5Zzjk3GOV-CNvFL-lVV-dxg_znsNfS-9r-wC6B9AnqTDu1XnUkOVp107Ouzht7qIxYhb0u9Szdpz78fwPtzOFWM448l8ET50v60nXHkok2G_gN_JeBhYXofOBlhqb3j9N28QKbIICKTAF-n3IAxqUjc?purpose=inline)

**4. Active Directory / Domain Controller**

Manages centralized authentication, users, computers and policies in a Windows domain.

Example: An employee logs in using a company username and password.

[Dynamic Host Configuration Protocol (DHCP) Server :: Demyank's Tlog](https://images.openai.com/static-rsc-4/RUb_ibpH8SSuB5Zfprm2LR76vSSYtUfdTe9CH60Z8zLDPcZmmQfB9KOA2SUX5O3HH7ZvEQpYsh_JHhBEpZilgQb_LxBYbOA6C6jyjR52fp975GkuD0jdeokC352L_tWVvGS9UOjMaU2qr_AOXJ4gKxvfIOP1mAkVNOl088WZz9I?purpose=inline)

**5. DHCP Server**

Automatically assigns IP addresses and other network configuration to clients.

Example: Your office laptop receives an IP address automatically when connected to Wi-Fi.

[Design a Domain Name System. 🗂️ 1. Functional Requirements | by Ankit Kumar Srivastava | Medium](https://images.openai.com/static-rsc-4/C8-Yii0b0QSdFzMXk_S5ko3Hx85DzVn6xpRRs6GYapGKVTM4piOHQCIKlNMx_6VGso6LPcYF88Mh3Tf7aUyDZUsQXQRWojnBP-OKaBWMYT1DWZtfp_RthbddAK7bsQPGWZWc-l67Om4GNl45FIrWAXT_N4MV5djkh4B1Q4dISo0?purpose=inline)

**6. DNS Server**

Resolves domain names into IP addresses.

Example: Converts `google.com` into an IP address so your computer can connect to the service.

### **Quick revision table**

| Server type       | Main function              |
| ----------------- | -------------------------- |
| Web               | Hosts websites             |
| Database          | Stores data                |
| File              | Shares files               |
| Domain Controller | Centralized authentication |
| DHCP              | Assigns IP addresses       |
| DNS               | Resolves domain names      |

## **30–40 Minutes: What is Windows Server?**

[Deploying Windows Server from Scratch (Part 1) – Random IT-Blog](https://images.openai.com/static-rsc-4/hhJfcx5yWXnvvYOfLR5j3kpQ9uaq_BTf4hjpN-7E-6TYTWBl0iKP4vcJgpzfNoUrlr1IltphDAwGpOVFc5_4MG3eSmzy8xJkzcVMSM7LWk2WuB85mIGl9IU6draUcLHO2Ruu7PgRFj9UIApna60QOZvKN7GeBA_vI9iiP9ySBbI?purpose=inline)

[random-it-blog.de](https://random-it-blog.de/posts/deploying-windows-server-environment-from-scratch-part-1/?utm_source=chatgpt.com)

### **4.1 Definition**

Windows Server is a server operating system developed by Microsoft. It is designed to provide services and manage IT infrastructure in organizations.

Unlike Windows 11, which is primarily designed for individual users, Windows Server is designed to provide centralized services to multiple users and devices.

### **4.2 Important Windows Server features**

| Feature                 | Purpose                        |
| ----------------------- | ------------------------------ |
| Active Directory        | Manages users and computers    |
| DNS                     | Resolves domain names          |
| DHCP                    | Assigns IP addresses           |
| IIS                     | Hosts websites                 |
| File Services           | Shares files                   |
| Hyper-V                 | Creates virtual machines       |
| Group Policy            | Applies centralized policies   |
| Remote Desktop Services | Provides remote desktop access |

### **4.3 Real-world office example**

Imagine a company with 100 employees.

The IT administrator creates:

- One Domain Controller for centralized authentication.
- One File Server for shared company documents.
- One DHCP Server for automatic IP assignment.
- One IIS Server for hosting an internal company portal.

All employee computers connect to these services through the company network.

### **40–45 Minutes: Server scenario**

Ask students:

"A company has 100 employees. The IT department wants every employee to use one company username and password to log in to their office computer. Which Windows Server technology can help?"

Expected answer: Active Directory Domain Services (AD DS), with a Domain Controller.

Explain that DNS is also important for Active Directory domain operations.

# **PART 2 – Understanding Clients**

## **45–55 Minutes: What is a Client?**

[ইয়ামাহায় চাকরির সুযোগ, প্রভিডেন্ট ফান্ড, গ্র্যাচুইটি ও বিমাসহ আকর্ষণীয় সুবিধা](https://images.openai.com/static-rsc-4/f9cLJFOxwXLPB9Lfy8TUgQAfhaBzBa1Vr72FcwFcHHsdnlweXiWNHNI9X8WBWyAwtiWBMr3VG32wR06wZvzJpuZac4aJ3O37tjFiWLUxjl2esMB-m_f1AYdMpqZC6acXZ_seGSRA1SBZYNk2Yczz6af0LUwwVLYI_NxutXB8ALw?purpose=inline)

[channel24bd.tv](https://www.channel24bd.tv/jobs/article/320948/%E0%A6%87%E0%A6%AF%E0%A6%BC%E0%A6%BE%E0%A6%AE%E0%A6%BE%E0%A6%B9%E0%A6%BE%E0%A7%9F-%E0%A6%9A%E0%A6%BE%E0%A6%95%E0%A6%B0%E0%A6%BF%E0%A6%B0-%E0%A6%B8%E0%A7%81%E0%A6%AF%E0%A7%8B%E0%A6%97-%E0%A6%AA%E0%A7%8D%E0%A6%B0%E0%A6%AD%E0%A6%BF%E0%A6%A1%E0%A7%87%E0%A6%A8%E0%A7%8D%E0%A6%9F-%E0%A6%AB%E0%A6%BE%E0%A6%A8%E0%A7%8D%E0%A6%A1-%E0%A6%97%E0%A7%8D%E0%A6%B0%E0%A7%8D%E0%A6%AF%E0%A6%BE%E0%A6%9A%E0%A7%81%E0%A6%87%E0%A6%9F%E0%A6%BF-%E0%A6%93-%E0%A6%AC%E0%A6%BF%E0%A6%AE%E0%A6%BE%E0%A6%B8%E0%A6%B9-%E0%A6%86%E0%A6%95%E0%A6%B0%E0%A7%8D%E0%A6%B7%E0%A6%A3%E0%A7%80%E0%A7%9F-%E0%A6%B8%E0%A7%81%E0%A6%AC%E0%A6%BF%E0%A6%A7%E0%A6%BE?utm_source=chatgpt.com)

### **5.1 Definition**

A **client is a computer, device or software application that requests and uses services provided by a server.**

In simple words:

Server provides the service. Client uses the service.

### **5.2 Real-world examples**

| Situation                | Client            | Server                      |
| ------------------------ | ----------------- | --------------------------- |
| Opening Google           | Chrome browser    | Google's web infrastructure |
| Office login             | Employee laptop   | Domain Controller           |
| Opening shared documents | Office computer   | File Server                 |
| Watching YouTube         | Smart TV / mobile | YouTube servers             |
| Checking bank balance    | Banking app       | Banking backend servers     |

### **5.3 Important concept**

A client is not necessarily a desktop computer.

A client can be:

- Desktop computer.
- Laptop.
- Smartphone.
- Tablet.
- Web browser.
- Mobile application.
- Software application.

### **Classroom example**

Ask:

"When you open YouTube on your mobile, which one is the client?"

Answer: Your mobile device and YouTube application/browser act as the client.

"When does the server come into the picture?"

Answer: When the application requests video data and other content from YouTube's servers.

## **55–65 Minutes: What is Windows Client?**

[Announcing the first Insider Preview for Windows 11 | Windows Insider Blog](https://images.openai.com/static-rsc-4/vZsXeU_F5-2iMw_S0Ksc7vxF-Gpk5kJ1YgAon4wy7Gz_gLbxU6OH2H9tq36vIZazK6mn7cS7C-oPRzfc2xnLYbORmKbnw3AIb-reuaQKeJRTBN33czZnKf3V-QDZH5b8Gu9xWK1v4otCeBY_v1vL0u8UMlkAkY9ZFhCvCDIC6XU?purpose=inline)

[blogs.windows.com](https://blogs.windows.com/windows-insider/2021/06/28/announcing-the-first-insider-preview-for-windows-11/?utm_source=chatgpt.com)

### **6.1 Definition**

Windows Client refers to Microsoft's desktop operating systems designed primarily for end users.

Examples:

- Windows 10.
- Windows 11.

These operating systems are commonly installed on office desktops, laptops and personal computers.

### **6.2 Important features**

| Feature          | Explanation                             |
| ---------------- | --------------------------------------- |
| Desktop GUI      | User-friendly graphical interface       |
| File Explorer    | Manage files and folders                |
| Device Manager   | Manage hardware and drivers             |
| Task Manager     | Monitor CPU, RAM and processes          |
| Windows Defender | Built-in security protection            |
| Networking       | Connect to LAN and Wi-Fi                |
| Remote Desktop   | Connect to supported remote computers   |
| Domain Join      | Join a supported Windows domain edition |

### **6.3 Windows Client in an organization**

Suppose you join a company as a Desktop Support Engineer.

You receive a laptop with Windows 11.

Your responsibilities may include:

1. Installing Windows.
2. Installing device drivers.
3. Configuring Wi-Fi and LAN.
4. Installing business applications.
5. Joining the company domain, if applicable.
6. Troubleshooting login issues.
7. Resolving printer and hardware problems.

### **6.4 Important Windows Client tools**

| Tool            | Run command    | Purpose                     |
| --------------- | -------------- | --------------------------- |
| Task Manager    | `taskmgr`      | Check CPU and RAM           |
| Device Manager  | `devmgmt.msc`  | Check hardware              |
| Services        | `services.msc` | Manage services             |
| Control Panel   | `control`      | System settings             |
| Command Prompt  | `cmd`          | Execute commands            |
| PowerShell      | `powershell`   | Administrative commands     |
| Event Viewer    | `eventvwr.msc` | Check system logs           |
| Disk Management | `diskmgmt.msc` | Manage disks and partitions |

## **65–75 Minutes: Windows Server vs Windows Client**

[Windows Server 2022 : IIS : Install : Server World](https://images.openai.com/static-rsc-4/qVuC_iWBn-IV7-YHzkhLIpsSR1SQcCxAdFre0E_9ImlFvBdOpxCq0Bi2XGIKt3rm1KoXKHECAHdK_zhRLpU9I7v37KvSsaf3ZQjDpaYeuJax9Dw7wUAWkEQZI_MaMN5WQN82EE9_AyAPidWOYKr3w5y9te55z3s-oC06Nx7QsG0?purpose=inline)

**Windows Server**

- Provides centralized services.
- Manages users and computers.
- Hosts applications and websites.
- Supports server roles.

[Настройка ОС и офисного ПО для бизнеса | ITRise](https://images.openai.com/static-rsc-4/uN_e8kOTWH3VVQj6yBzcYpZENS_c0gGuEgLq_b7-SzQKU4LgDAhkGS-8ImfmQNBNyHVDsWjCfRRs62BUYqrWdu53xDuK8ml5kSYBbHgdapR95WqW6wSdcMS20ZBldAtd-DJiigs5Of9cxq-lfPHvkfPya3kT7gNo6ppPx3bYnvE?purpose=inline)

**Windows Client**

- Used by end users.
- Runs desktop applications.
- Connects to networks.
- Accesses server resources.

| Feature                 | Windows Server                                                            | Windows Client                             |
| ----------------------- | ------------------------------------------------------------------------- | ------------------------------------------ |
| Main purpose            | Provide services                                                          | Consume services and run user applications |
| Users                   | Supports server workloads for many clients                                | Designed for individual interactive use    |
| AD DS Domain Controller | Yes, supported                                                            | No                                         |
| IIS                     | Yes                                                                       | Supported on editions with IIS features    |
| Hyper-V                 | Supported on suitable editions                                            | Available on supported editions            |
| File sharing            | Yes                                                                       | Yes                                        |
| GUI                     | Available with Desktop Experience; Server Core has no traditional desktop | Yes                                        |
| Examples                | Server 2022, Server 2025                                                  | Windows 10, Windows 11                     |

**Important:** Windows Client can also provide services, such as file sharing, but Windows Server is designed for centralized enterprise workloads and server roles.

### **Ask students**

"Can a Windows 11 computer access files stored on Windows Server?"

Expected answer: Yes, provided network connectivity, sharing and permissions are configured correctly.

## **75–80 Minutes: How Server and Client Communicate**

[7. HTML Forms](https://images.openai.com/static-rsc-4/S-MA0RobXL8vEiWSBjKGjKrapD21O30oR0UT03r0WtS3c-6k3OZpYWJOAxAw7WJvWYNyO-gpRdPohWqQTl55n1D8Csgg3AmfH1Bja8JvokqwzkzhQq3MoXuu10wTmaoefgmGK5B-tihQUzJlXZNlijIwSi-V0nFE9Xg1me53UWE?purpose=inline)

[slides.com](https://slides.com/lecturergdm/web-7-forms?utm_source=chatgpt.com)

Explain the following flow:

1. Client connects to the network.
2. Client gets an IP address, usually through DHCP.
3. Client uses DNS to resolve the server name.
4. Client sends a request to the server.
5. Server checks the request and applicable permissions.
6. Server returns the requested data or service.

**Example:**

An employee opens:

`\\FILESERVER\HR`

- Client: Employee's Windows 11 laptop.
- Server: Windows File Server.
- Protocol: SMB.
- Resource: HR shared folder.
- Authentication: User credentials and permissions.

# **PART 3 – Practical Demonstration**

## **80–90 Minutes: Practical 1 – Check Client Network Information**

**Objective:** Teach students to identify their computer's network configuration.

Open Command Prompt.

### **Step 1: Check computer name**

```
hostname
```

Explanation: Displays the computer's hostname.

### **Step 2: Check IP configuration**

```
ipconfig
```

Explanation: Displays the IP address, subnet mask and default gateway.

### **Step 3: Display detailed network information**

```
ipconfig /all
```

Students should identify:

- Host Name
- IPv4 Address
- Subnet Mask
- Default Gateway
- DNS Servers
- Physical Address (MAC)

### **Step 4: Test network connectivity**

```
ping 8.8.8.8
```

Explanation: Tests connectivity to a public IP address.

### **Step 5: Test DNS resolution**

```
nslookup google.com
```

Explanation: Queries DNS to resolve the domain name.

**Ask students:** What happens if the computer has an IP address but cannot resolve domain names?

Expected answer: It may indicate a DNS configuration or DNS connectivity problem.

## **90–100 Minutes: Practical 2 – Create a Shared Folder**

**Objective:** Understand how a client accesses resources from another computer.

[How To Connect Two Computers With an Ethernet Cable - Tech News Today](https://images.openai.com/static-rsc-4/WDLqpxa0AKJliMKT9obi_nZCL6AH5tULFf4qepM_cM3mTsMS9LMPNvLX9wziSwEDCTQaZex6aGs-gGzCMaWOWqV1Fuu3IYLjgXPsOdbpt1YQhgni6brJ-D0xWXBEp1sQ67WMcTUchRRo3EOnbMiHrmckiaOBESZMV2CWaYGhK6I?purpose=inline)

[technewstoday.com](https://www.technewstoday.com/connect-two-computers-with-ethernet/?utm_source=chatgpt.com)

### **Step 1: Create a folder**

On the computer acting as the server, create:

```
C:\CompanyData
```

### **Step 2: Create a sample file**

Create:

```
C:\CompanyData\Welcome.txt
```

Add:

```
Welcome to the company shared folder.
```

### **Step 3: Enable folder sharing**

1. Right-click CompanyData.
2. Select Properties.
3. Open Sharing.
4. Select Advanced Sharing.
5. Enable Share this folder.
6. Set the share name to CompanyData.
7. Configure appropriate permissions.

For a controlled classroom lab, grant access only to the intended lab account or group. Do not use Everyone with Full Control on a production network.

### **Step 4: Access from another computer**

On the client computer, press `Windows + R`.

Enter:

```
\\SERVER-IP\CompanyData
```

Example:

```
\\192.168.1.10\CompanyData
```

The client should be able to access the shared folder if network discovery, firewall, sharing and permissions are correctly configured.

### **Step 5: Explain the result**

The first computer is acting as the file server.

The second computer is acting as the client.

Both computers are communicating through the network using SMB.

**Important:** This practical demonstrates basic file sharing between Windows computers. It does not require Active Directory or a Windows Server domain.

# **PART 4 – Interview Preparation**

## **100–120 Minutes: 20 Most Important Beginner IT Interview Questions**

Use the following questions for mock interviews.

### **Basic Server Questions**

**Q1. What is a server?**

A server is a computer or software system that provides services, resources or data to other computers over a network.

Example: A file server provides shared files to office employees.

**Q2. What is a client?**

A client is a device or application that requests and uses services provided by a server.

Example: A laptop accessing a shared folder.

**Q3. What is the difference between a server and a client?**

A server provides services, whereas a client requests and uses those services.

**Q4. What is Windows Server?**

Windows Server is Microsoft's server operating system designed to provide services such as authentication, file sharing, DNS, DHCP and web hosting.

**Q5. What is Windows Client?**

Windows Client refers to desktop operating systems such as Windows 10 and Windows 11, primarily designed for end users.

### **Server Types and Services**

**Q6. What is a File Server?**

A file server stores and shares files centrally so multiple authorized users can access them.

**Q7. What is a Web Server?**

A web server hosts websites and delivers web content to browsers using HTTP or HTTPS.

Examples: IIS, Apache and Nginx.

**Q8. What is a Database Server?**

A database server stores and manages data and allows applications or authorized clients to access it.

Example: Microsoft SQL Server.

**Q9. What is Active Directory?**

Active Directory Domain Services is a Microsoft directory service used to centrally manage users, computers, groups and authentication in a Windows domain.

**Q10. What is DHCP?**

DHCP stands for Dynamic Host Configuration Protocol. It automatically provides IP configuration to network clients.

### **Networking Questions**

**Q11. What is DNS?**

DNS stands for Domain Name System. It translates domain names into IP addresses.

Example: Resolving google.com.

**Q12. What is an IP address?**

An IP address is a logical network address used to identify and communicate with devices on an IP network.

Example: 192.168.1.10.

**Q13. What is a Default Gateway?**

A default gateway is the device, usually a router or Layer 3 switch, that forwards traffic from a local network to other networks.

**Q14. What is the difference between a private and public IP address?**

Private IP addresses are used within private networks, while public IP addresses are globally routable on the internet.

Examples:

- Private: 192.168.1.10
- Public: 8.8.8.8

**Q15. What is the purpose of the ping command?**

Ping tests IP connectivity between devices using ICMP Echo messages.

Example:

```
ping 192.168.1.1
```

### **Desktop Support and Troubleshooting**

**Q16. What will you do if a computer is not connecting to the internet?**

1. Check physical or Wi-Fi connectivity.
2. Check IP configuration using ipconfig.
3. Verify the default gateway.
4. Ping the gateway.
5. Test connectivity to a public IP.
6. Check DNS using nslookup.
7. Check proxy, firewall and adapter settings if required.

**Q17. What is the difference between RAM and ROM?**

RAM is volatile memory used by the computer to store data temporarily while programs are running.

ROM is non-volatile memory used to store firmware and other persistent instructions.

**Q18. What is the difference between HDD and SSD?**

HDD uses spinning magnetic disks, whereas SSD uses flash memory.

SSDs generally provide faster read/write performance and have no moving mechanical parts.

**Q19. What is a Workgroup and a Domain?**

A Workgroup is a decentralized network model where computers manage their own local accounts.

A Domain is a centrally managed network environment where users and computers can be managed through services such as Active Directory Domain Services.

**Q20. What is the difference between HTTP and HTTPS?**

HTTP is a protocol used to transfer web data.

HTTPS uses HTTP over TLS to encrypt communication and help authenticate the server.

Default ports:

- HTTP: 80
- HTTPS: 443

# **Final 5-Minute Revision Activity**

Ask students to identify whether the following are servers or clients.

| Example                     | Answer             |
| --------------------------- | ------------------ |
| Office laptop               | Client             |
| Windows Domain Controller   | Server             |
| Employee mobile phone       | Client             |
| Company file storage system | Server             |
| Chrome browser              | Client application |
| IIS hosting a website       | Server software    |
| Windows 11 desktop          | Client OS          |
| Windows Server 2022         | Server OS          |

### **Homework / Practice Questions**

1. Draw a client-server architecture diagram.
2. Explain five types of servers with examples.
3. Write the difference between Windows Server and Windows Client.
4. Execute `ipconfig /all` and identify all network details.
5. Explain what happens when an employee logs in to a domain-joined computer.
6. Explain how a client accesses a shared folder from a file server.

# **Trainer's Closing Summary**

**Remember these three concepts:**

- Server = Provides services.
- Client = Requests and uses services.
- Network = Connects clients and servers.

Real-world example:

When an employee opens a shared company document from their Windows 11 laptop:

1. Windows 11 laptop acts as the client.
2. Windows Server acts as the file server.
3. Network provides communication.
4. SMB protocol transfers the file.
5. Permissions determine whether the employee can access it.

This is the foundation of enterprise IT infrastructure.

# **Recommended classroom whiteboard diagram**

Use this simple diagram at the end of the session:

**CENTRAL SERVER**

Windows Server

AD DS | DNS | DHCP | File Sharing | IIS

LAN / Network

Windows 11 Laptop

Client

Office Desktop

Client

Mobile Phone

Client

**Trainer tip:** Spend more time on the difference between a server and a client, DHCP, DNS, file sharing and domain login. These fundamentals are especially useful for fresher Desktop Support, Service Desk and IT Support interviews.

For the next class, a natural continuation would be **IP addressing, subnet mask, default gateway, DNS, DHCP and LAN networking**, with practical troubleshooting exercises.
# **Difference Between Nano Server vs Docker Container**

First, understand one important thing: **Nano Server and Docker Containers are not competitors. They are two different concepts, and they can work together.**

- **Nano Server** is a lightweight Windows Server environment / container base image.
- **Docker Container** is an isolated environment used to package and run an application with its dependencies.

## **1. What is Nano Server?**

[Microsoft Makes the Case for Windows Server 2016 -- Redmondmag.com](https://images.openai.com/static-rsc-4/LYL4ZvZW6814azxOFilx6zJNu0ujZ5hxUXhjPNOMW6bk5Oi65tK3pXuGmxrLp44Fde567Pe0veI7nI694RbCo5CqJrwaCXhKzlOzA5fRQAYWsFCcALoDmXHLFS9MBJf_XQQsOaBPJ6tJzpFXyi_ybU6rxlRHYtNP6IBvuPRTlnA?purpose=inline)

[redmondmag.com](https://redmondmag.com/articles/2016/10/18/the-case-for-windows-server-2016.aspx?utm_source=chatgpt.com)

Nano Server is a minimal-footprint Windows Server environment designed for specific workloads.

**Example:**

Suppose you want to run a lightweight application on Windows.

Instead of using a complete Windows Server with GUI, you can use a Nano Server container image if your application supports it.

Features:

- Very lightweight.
- No traditional GUI.
- Minimal operating system components.
- Smaller attack surface.
- Supports specific container workloads.

## **2. What is a Docker Container?**

[How to Dockerize Machine Learning Applications Built with H2O, MLflow, FastAPI, and Streamlit | by Kenneth Leung | TDS Archive | Medium](https://images.openai.com/static-rsc-4/NR1XroK_WhZcyAP-YgEbXA3q9mdgm-UqVRt-_9zhmjt5yofDNuNwZwcPv44NQBL0-Q-G_YBVnQKjrGbw_XRe-N7NRHyrics5ouBMjpldmvoiwzKZDXeIRob0uV4xFHhauVknU_Mt2JcdpBA_nSYAdodfXnlqtnrxAtpn-r_Ev-c?purpose=inline)

[medium.com](https://medium.com/data-science/how-to-dockerize-machine-learning-applications-built-with-h2o-mlflow-fastapi-and-streamlit-a56221035eb5?utm_source=chatgpt.com)

Docker Containers allow developers to package applications along with their required dependencies into isolated environments.

**Example:**

Suppose you have three applications:

- HR Management System
- Payroll Application
- Employee Portal

You can run each application in a separate Docker container on the same host.

Each container has its own application environment.

Features:

- Application isolation.
- Portable deployment.
- Lightweight compared to separate VMs.
- Faster application deployment.
- Easy scaling and management.

## **3. Nano Server vs Docker Container**

| Feature             | Nano Server                          | Docker Container                         |
| ------------------- | ------------------------------------ | ---------------------------------------- |
| What is it?         | Minimal Windows Server environment   | Application isolation environment        |
| Purpose             | Provide a lightweight OS environment | Run applications in isolation            |
| GUI                 | No traditional GUI                   | Depends on the containerized application |
| Resource usage      | Minimal footprint                    | Generally lightweight                    |
| Management          | Remote management                    | Docker CLI / container tools             |
| Application support | Specific supported workloads         | Depends on container image and runtime   |
| Example             | Nano Server base image               | HR application container                 |

## **4. How do they work together?**

This is the most important concept for your students.

[Understanding Docker "Container Host" vs. "Container OS" for Linux and Windows Containers](https://images.openai.com/static-rsc-4/zfj9LX1z0K8KLE3R8dCYfH1aCISSXthU6KplMGpwaSpv1-UwoDajqhNRHNTlCtk4UXLYyo7pRqXXYlX4A0n9b_R9IquRj9zJfvmBL5MtAZxcYjfsCahX-J1nQ9Jo5gCkRyTnEJUest_BlkzkkB_3TYDoUPBFaBcmRm2N3vW4GUQ?purpose=inline)

[floydhilton.com](https://www.floydhilton.com/docker/2017/03/31/Docker-ContainerHost-vs-ContainerOS-Linux-Windows.html?utm_source=chatgpt.com)

Imagine the following architecture:

**Physical Windows Server**

Host operating system

**Container Runtime**

Docker-compatible container runtime

**Container 1**

Nano Server image

Application A

**Container 2**

Server Core image

Application B

Here:

- Windows Server provides the host environment.
- Container runtime manages containers.
- Nano Server or Server Core images provide the container environment.
- Applications run inside the containers.

## **5. Practical example using Docker**

Let's see how to download a Nano Server image.

Open PowerShell or Docker CLI on a configured Windows container host.

**Step 1: Download Nano Server image**

```
docker pull mcr.microsoft.com/windows/nanoserver:ltsc2022
```

**Step 2: Check downloaded images**

```
docker images
```

**Step 3: Run a Nano Server container**

```
docker run -it mcr.microsoft.com/windows/nanoserver:ltsc2022 cmd
```

**Step 4: Check the container environment**

Inside the container:

```
hostname
```

You are now working inside a Nano Server container.

Note: This example requires a compatible Windows container host, container runtime and matching Windows version compatibility. The exact image tag should match your host environment.

## **6. Understand with a simple real-world analogy**

Imagine a restaurant:

[Small Commercial Kitchen Setup: Maximize Efficiency in Limited Space - MixHoReCa](https://images.openai.com/static-rsc-4/ej60d0cNjHn7uwMLw5FGoeU3OcUYzdQqQMnbuMb7yXAvVB5kddvoHIbqVeJZSGJRr320IhxBZteE1cT7sigcuK0NViEh0p-Gn-nVPAmbtRf4ofoU4JpTJ8l7sFHudDokoGdj5OheTXr2YJDQ5CDXcOOMD6gPsGLzQBx2Ytlohjw?purpose=inline)

**Nano Server = Kitchen**

A lightweight environment with the necessary facilities to prepare specific dishes.

[Апорт Актобе. Доставка еды Актобе. Меню Апорт Актобе.  - Актобе](https://images.openai.com/static-rsc-4/G8gan5WKNbbh_gDoEKYK0r8rWwSVfzLjZk-yKaN6xNmig02lC0YF6Al7H3Viir7DDQGUlC3QnbQE4jkTej5rO5JqCRPE-XDXNYzLr4HRTEnLgMtBQQ7lsdlMsM2OAb1CJjSqBHae_uZ1HL014aOS62MVtIqiCkrxfCw0rMdOUzs?purpose=inline)

**Docker Container = Packed meal**

A packaged application environment that can be deployed and run independently.

## **7. Interview questions**

**Q1. Is Nano Server a Docker container?**

No. Nano Server is a Windows Server environment that can be used as a container base image. Docker containers are isolated running application environments.

**Q2. Can Docker run Nano Server images?**

Yes, using a compatible Windows container runtime and host.

**Q3. What is the main purpose of Docker?**

To package, deploy and run applications in isolated containers.

**Q4. Can multiple Docker containers run on one server?**

Yes. Multiple containers can run on the same compatible host.

**Q5. What is the difference between a Docker image and a Docker container?**

- Image = Blueprint or template.
- Container = Running instance created from that image.

## **Final revision**

**Remember these two definitions:**

- Nano Server = Lightweight Windows Server environment.
- Docker Container = Isolated environment to run an application.

**Nano Server can be used inside a Docker container as its base image.**

**Ask your students:** If I want to run three different applications on one Windows Server without creating three separate virtual machines, which technology would I use?

Expected answer: Docker Containers.
