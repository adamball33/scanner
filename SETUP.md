# SDR-Scanner-Stack Setup Guide

This guide provides step-by-step instructions for setting up a complete SDR scanner stack, including `sdrtrunk`, `rdio-scanner`, and `Scanner-map`. The setup is based on Docker Compose to simplify the deployment and management of the services.

This guide assumes you are following **Option A** from the `ARCHITECTURE.md` document (`sdrtrunk` → `rdio-scanner` → `Scanner-map`).

## 1. Prerequisites

Before you begin, ensure you have the following:

*   **Docker and Docker Compose:** Installed on your system.
*   **RTL-SDR Dongle:** A compatible RTL-SDR dongle connected to your computer.
*   **`sdrtrunk`:** The latest version of `sdrtrunk` installed on your host machine. You can download it from the [sdrtrunk releases page](https://github.com/DSheirer/sdrtrunk/releases).
*   **API Keys (for `Scanner-map`):**
    *   **Geocoding API Key:** A Google Maps Geocoding API key or a LocationIQ API key.
    *   **Discord Bot Token:** A Discord bot token if you want to use the Discord integration.
    *   **RadioReference.com Account:** A premium RadioReference.com account to export talkgroup information.

## 2. Host System Preparation

### 2.1. Install RTL-SDR Drivers

You need to install the drivers for your RTL-SDR dongle on your host machine so that `sdrtrunk` can access it. The recommended way to do this is by installing the `rtl-sdr` library.

**On Debian/Ubuntu-based systems:**
```bash
sudo apt-get update
sudo apt-get install rtl-sdr
```

**On Windows:**
Follow the instructions on the [RTL-SDR.com blog](https://www.rtl-sdr.com/rtl-sdr-quick-start-guide/).

### 2.2. Install `sdrtrunk`

Download and install the `sdrtrunk` application on your host machine. Follow the installation instructions provided on the [sdrtrunk wiki](https://github.com/DSheirer/sdrtrunk/wiki/Getting-Started).

## 3. Docker Compose Setup

### 3.1. Directory Structure

We will create a directory to hold the configuration and data for our scanner stack. We recommend using a directory like `/opt/sdr-stack`.

```bash
sudo mkdir -p /opt/sdr-stack/rdio-scanner/audio
sudo mkdir -p /opt/sdr-stack/rdio-scanner/db
sudo mkdir -p /opt/sdr-stack/scanner-map/config
sudo mkdir -p /opt/sdr-stack/scanner-map/db
sudo mkdir -p /opt/sdr-stack/scanner-map/audio
```

## 4. Configuration Details

### 4.1. `sdrtrunk` Configuration

1.  **Open `sdrtrunk`** on your host machine.
2.  **Configure your tuner(s)** to receive the desired trunked radio system.
3.  **Configure Recordings:**
    *   Go to the **Playlist Editor**.
    *   Select the system you want to record.
    *   In the **Recording** tab for that system, set the **Recording Output Directory** to the directory you created earlier: `/opt/sdr-stack/rdio-scanner/audio`.
    *   Ensure that `sdrtrunk` is configured to create recordings for the talkgroups you are interested in.

### 4.2. `rdio-scanner` Configuration

The `docker-compose.yml` file will configure `rdio-scanner` to use the "Dirwatch" method. It will watch the `/opt/sdr-stack/rdio-scanner/audio` directory for new recordings from `sdrtrunk`.

After starting the stack, you will need to configure the downstream to `Scanner-map`:

1.  **Access the `rdio-scanner` web UI** at `http://<your-server-ip>:8080`.
2.  **Go to Config > Downstreams.**
3.  **Click "New downstream".**
4.  **Set the Endpoint URL** to `http://scanner-map:3306`.
5.  **Enter the API Key.** Use the value of `SECRET_API_KEY` from your `scanner-map` `.env` file.
6.  **Save the downstream.**

### 4.3. `Scanner-map` Configuration

`Scanner-map` is configured using an `.env` file in the `/opt/sdr-stack/scanner-map/config` directory. A template for this file is provided in `.env.template`.

**Note on the database:** The `Scanner-map` database (`botdata.db`) will be created in the `/opt/sdr-stack/scanner-map/db` directory on your host machine.

## 5. Running the Stack

Once you have created the `docker-compose.yml` and the `.env` file, you can start the stack:

```bash
cd /opt/sdr-stack
docker-compose up -d
```

## 6. Troubleshooting

*   **Check the logs:** Use `docker-compose logs -f <service_name>` to view the logs for a specific service (`rdio-scanner` or `scanner-map`).
*   **Permissions:** Ensure that the directories you created have the correct permissions for the Docker containers to write to them.
*   **Firewall:** Make sure that the ports for the web interfaces (8080 for `rdio-scanner` and 80 for `Scanner-map`) are open on your firewall.
