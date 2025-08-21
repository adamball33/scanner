# SDR Scanner Stack

This project provides a complete, containerized SDR scanner stack using Docker Compose. It integrates `sdrtrunk`, `rdio-scanner`, and `Scanner-map` to provide a powerful and flexible solution for monitoring, recording, and mapping trunked radio communications.

## Features

*   **Trunked Radio Decoding:** `sdrtrunk` decodes a wide variety of trunked radio protocols.
*   **Web-based Listening:** `rdio-scanner` provides a user-friendly web interface for listening to scanner audio, with mobile apps available.
*   **Real-time Mapping:** `Scanner-map` transcribes radio calls, extracts locations, and displays them on a real-time map.
*   **AI-Powered Transcription and Geocoding:** `Scanner-map` uses AI to transcribe audio and identify locations.
*   **Discord Integration:** `Scanner-map` can send transcriptions and alerts to Discord.
*   **Containerized and Easy to Deploy:** The entire stack is containerized using Docker Compose, making it easy to deploy and manage.

## Getting Started

### Prerequisites

*   **Docker and Docker Compose:** Installed on your system.
*   **RTL-SDR Dongle:** A compatible RTL-SDR dongle connected to your computer.
*   **`sdrtrunk`:** The latest version of `sdrtrunk` installed on your host machine.
*   **Git:** Installed on your system.
*   **API Keys:** API keys for `Scanner-map` (see the `Scanner-map` Configuration section).

### Installation

1.  **Create the project directory:**
    ```bash
    sudo mkdir -p /opt/sdr-stack
    cd /opt/sdr-stack
    ```

2.  **Clone the `Scanner-map` repository:**
    ```bash
    git clone https://github.com/poisonednumber/Scanner-map.git
    ```

3.  **Create the directory structure:**
    ```bash
    sudo mkdir -p ./rdio-scanner/audio
    sudo mkdir -p ./rdio-scanner/db
    sudo mkdir -p ./scanner-map/config
    sudo mkdir -p ./scanner-map/db
    sudo mkdir -p ./scanner-map/audio
    ```

4.  **Copy the `docker-compose.yml` file:**
    Copy the `docker-compose.yml` file from this repository to the `/opt/sdr-stack` directory.

5.  **Create the `Scanner-map` configuration file:**
    Create a file named `.env` in the `/opt/sdr-stack/scanner-map/config` directory. A template for this file is provided in `.env.template`.

6.  **Start the stack:**
    ```bash
    docker-compose up -d
    ```

## Configuration

For detailed configuration instructions, please refer to the following documents:

*   **[SETUP.md](SETUP.md):** Detailed, step-by-step instructions for configuring `sdrtrunk`, `rdio-scanner`, and `Scanner-map`.
*   **[ARCHITECTURE.md](ARCHITECTURE.md):** An overview of the different integration architectures.

### `Scanner-map` `.env` file

The `.env` file in `/opt/sdr-stack/scanner-map/config` is the primary configuration file for `Scanner-map`. You must fill in the required values. A template with detailed explanations is provided in `.env.template`.

**Note on the database:** The `Scanner-map` database (`botdata.db`) will be created in the `/opt/sdr-stack/scanner-map/db` directory on your host machine.

## Usage

*   **`rdio-scanner` Web UI:** `http://<your-server-ip>:8080`
*   **`Scanner-map` Web UI:** `http://<your-server-ip>:80`

## Troubleshooting

Please refer to the [Troubleshooting](SETUP.md#6-troubleshooting) section in the `SETUP.md` file.
