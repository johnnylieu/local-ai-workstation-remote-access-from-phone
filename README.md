# Local AI Workstation with Remote Phone Access

A locally hosted AI workstation running Open WebUI and Ollama, with remote access from a mobile device through a private Tailscale network.

The goal of this project is to run AI models locally on dedicated hardware while allowing access to the Open WebUI interface from another authorized device.

## Project Overview

This setup provides:

- Local AI inference using Ollama.
- A browser-based interface through Open WebUI.
- Dedicated storage for AI models and application data.
- Remote access from a mobile device through Tailscale.
- Application-level authentication through Open WebUI.
- Private network access without router port forwarding or public exposure through Tailscale Funnel.

## Hardware

| Component | Specification |
|---|---|
| Computer | ASUS ROG GM700 |
| Operating System | Windows 11 Home |
| CPU | AMD Ryzen 7 7800X3D |
| GPU | NVIDIA RTX 5070 |
| GPU Memory | 12 GB |
| System Memory | 32 GB |
| Physical Storage | 1 TB |
| Dedicated AI Storage | 200 GB VHDX virtual disk |

## Software

| Software | Version / Configuration |
|---|---|
| Windows | Windows 11 Home |
| Ollama | 0.40.22 |
| Open WebUI Desktop | 0.1.4 |
| Tailscale | 1.106.6 |
| Git for Windows | 2.56.1.windows.2 |

## AI Models

The following models are installed in Ollama:

- `qwen9b-16k-balanced:latest`
- `qwen9b-8k:latest`
- `qwen3.5:9b`

The 16K configuration is used as the primary model because a larger context window is useful when working with longer prompts and visual inputs.

Vision capability was tested successfully with an image submitted through Open WebUI.

## System Architecture

The workstation runs the AI services locally.

### Ollama

- Runs the locally installed AI models.
- Provides the local API at `127.0.0.1:11434`.
- Uses a dedicated model storage directory.

### Open WebUI

- Provides the browser-based chat interface.
- Connects to the local Ollama service.
- Runs locally at `http://localhost:8080`.
- Uses application-level login authentication.

### Tailscale

- Connects the workstation and mobile device through a private tailnet.
- Provides remote access without configuring router port forwarding.
- Uses Tailscale Serve to proxy remote requests to Open WebUI.
- Funnel is disabled.

## Storage Configuration

A dedicated 200 GB VHDX virtual disk is used for the AI workstation, keeping AI models, application files, and related data separate from the main Windows installation.

This provides a dedicated storage area for the local AI environment and helps keep the workstation's files organized.

## Remote Access Configuration

Tailscale connects the Windows workstation and mobile device to the same private network.

Tailscale Serve is configured to forward incoming tailnet HTTP traffic to the local Open WebUI service.

The working PowerShell command is:

```powershell
tailscale serve --bg --http=80 8080
```

This maps:

```text
Incoming Tailscale HTTP traffic
             |
             v
       Tailscale Serve
             |
             v
  Local Open WebUI service
  http://127.0.0.1:8080
```

The actual private Tailscale URL is intentionally omitted from this public repository.

To access the interface remotely:

1. Install and connect Tailscale on the workstation.
2. Install and connect Tailscale on the authorized mobile device.
3. Confirm both devices belong to the same tailnet.
4. Open the private Tailscale URL in a mobile browser.
5. Sign in to Open WebUI using its application login.

## Security and Privacy

This project is designed for private remote access through Tailscale rather than direct public internet exposure.

### Important: Browser "Not Secure" Warning

During the remote-access demonstration, the mobile browser displays a **"Not Secure" warning** in the address bar.

This warning is expected with the current configuration and is important to understand.

The remote Open WebUI connection currently uses HTTP rather than browser-facing HTTPS. Tailscale Serve forwards the HTTP request through the private tailnet to the workstation's local Open WebUI service.

A browser-facing HTTPS certificate has not been successfully configured for this setup.

**What the warning means:**

- The browser identifies that the website is using HTTP rather than HTTPS.
- The browser does not have browser-facing TLS protection for this connection.
- Tailscale separately encrypts traffic between authorized devices through its private network.
- Tailscale's encrypted network transport is not the same as browser-facing HTTPS.
- The warning does not, by itself, mean that the service is publicly accessible or that Tailscale encryption is disabled.

**What this setup currently protects:**

- Remote connectivity is provided through the private Tailscale network.
- Tailscale encrypts traffic between connected devices using its WireGuard-based network.
- Tailscale Funnel is disabled.
- No router port forwarding is configured for Open WebUI.
- Access is subject to Tailscale network membership and applicable access policies.
- Open WebUI provides a separate application login.

**What could be improved:**

Browser-facing HTTPS should be configured and verified in a future improvement. Until then, the browser warning should be expected when using the current HTTP configuration.

### Two Layers of Access Control

Access involves two separate layers:

1. **Tailscale authentication and authorization:** Controls which devices can access the private tailnet.
2. **Open WebUI authentication:** Controls access to the application through its login.

These protections serve different purposes and should not be confused with browser-facing HTTPS.

### Private Information Excluded from This Repository

To reduce unnecessary disclosure, this public repository does not include:

- Actual Tailscale IP addresses.
- The private Tailscale hostname.
- Private device identifiers.
- Account email addresses or usernames.
- Passwords, authentication keys, or recovery codes.
- Private network configuration details that are not necessary to reproduce the project.

Do not commit `.env` files, credentials, authentication tokens, database backups, or other private configuration files.

## Testing and Verification

The following functionality has been tested:

- Open WebUI responds locally on the Windows workstation.
- Ollama runs locally and provides the installed models.
- The workstation and mobile device connect through Tailscale.
- Tailscale Serve successfully forwards remote HTTP requests to Open WebUI.
- Open WebUI loads in a mobile browser using cellular connectivity.
- A prompt containing an image can be submitted remotely and processed by the workstation.
- The workstation receives and responds to prompts submitted remotely.

These tests demonstrate that the remote access workflow works without requiring the mobile device to be connected to the home Wi-Fi network.

## Demonstration

[![Local AI Remote Access Demonstration](https://img.youtube.com/vi/YOUTUBE_VIDEO_ID/hqdefault.jpg)](https://www.youtube.com/watch?v=YOUTUBE_VIDEO_ID)

[**▶ Watch the full demonstration on YouTube**](https://www.youtube.com/watch?v=YOUTUBE_VIDEO_ID)

*Replace `YOUTUBE_VIDEO_ID` with the actual video ID after uploading the demonstration.*

## Repository Structure

```text
local-ai-workstation-remote-access-from-phone/
│
├── README.md
│
└── assets/
    └── videos/
        └── local-ai-remote-access-demo.mp4
```

The video file is optional if the demonstration is hosted on YouTube instead.

## Project Goals

This project demonstrates how to:

- Build a dedicated local AI workstation.
- Run AI models locally without relying on cloud inference for local model execution.
- Host a browser-based AI interface.
- Access the interface remotely from a mobile device.
- Use a private network instead of publicly exposing the application.
- Separate AI-related storage from the main Windows installation.

## Future Improvements

Potential improvements include:

- Configuring and verifying browser-facing HTTPS for the remote interface.
- Improving model performance and resource management.
- Expanding local model options.
- Improving backup and recovery procedures.
- Further tightening Tailscale access policies.

## Conclusion

This project combines local AI inference, a browser-based interface, and private remote connectivity.

Ollama handles local model execution, Open WebUI provides the user interface, and Tailscale provides remote connectivity between authorized devices.

The result is a locally hosted AI workstation that can be accessed remotely from a mobile device without requiring direct public exposure of the workstation's Open WebUI service.

The current implementation uses HTTP through Tailscale Serve, so the mobile browser displays a "Not Secure" warning. Tailscale provides encrypted transport between authorized devices, but browser-facing HTTPS remains a future improvement.