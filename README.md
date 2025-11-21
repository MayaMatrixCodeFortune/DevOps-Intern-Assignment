# DevOps Intern Assignment Submission - Anushka Kulkarni

This project demonstrates proficiency in Linux/Ubuntu system administration, web service deployment, scheduled monitoring, and integration with AWS CloudWatch using the AWS CLI.

## 🛠️ Environment Overview

| Component | Value/Configuration |
| :--- | :--- |
| **AWS Region** | Europe stokholm (eu-central-1) |
| **Instance Type** | t3.micro (Free Tier) |
| **Operating System** | Ubuntu Server 22.04 LTS |
| **Web Server** | Nginx |
| **Hostname** | anushka-devops |

---

## 📌 Part 1: Environment Setup

The goal was to set up the environment and configure the administrative user.

### Setup Steps

1.  A t2.micro Ubuntu EC2 instance was launched.
2.  The server's hostname was changed to **`anushka-devops`**.
3.  A new system user named **`devops_intern`** was created.
4.  **Password-less sudo privileges** were granted by adding the following line to the `/etc/sudoers` file via `sudo visudo`:
    ```
    devops_intern ALL=(ALL) NOPASSWD:ALL
    ```

### Deliverable Proof

* **Screenshot:** `WhatsApp Image 2025-11-21 at 5.18.59 PM.jpeg` (Shows hostname, `devops_intern` entry in `/etc/passwd`, and `sudo whoami` run by `devops_intern` outputting `root`).

---

## 🌐 Part 2: Simple Web Service Setup

Nginx was installed to serve a custom HTML page displaying dynamic system and instance information.

### Setup Steps

1.  **Nginx** was installed using `sudo apt install nginx -y`.
2.  The `index.html` file was created in `/var/www/html/`. Due to issues with fetching the Instance ID dynamically, the following command was used to hardcode the ID and dynamically fetch the Uptime and Date, using `sudo tee` to handle permissions:

    ```bash
    cat <<EOF | sudo tee /var/www/html/index.html > /dev/null
    <!DOCTYPE html>
    <html>
    <p><b>Intern Name:</b> <span style="color: #007bff;">Anushka Kulkarni</span></p>
        <p><b>AWS Instance ID:</b> <code style="...;">i-0af7b4d621187ce14</code></p>
        <p><b>Server Uptime:</b> <span style="...;">$(uptime -p | cut -d ' ' -f 2-)</span></p>
        <p style="...;">Report generated on $(date).</p>
    </html>
    EOF
    ```

### Deliverable Proof

* **Screenshot:** `image_d519f9.png` (Shows the webpage accessed via the instance's public IP, displaying Name, Instance ID, and Uptime).

---

## 📊 Part 3: Monitoring Script

A Bash script was created to gather key system metrics and a cron job was configured for automation.

### `system_report.sh` Script Content

* **File:** `system_report.sh` (Saved separately)
* **Location:** `/usr/local/bin/system_report.sh`
* **Function:** Gathers current Date, Hostname, Uptime, CPU/Memory/Disk usage, and Top 3 CPU processes.

### Cron Configuration

* **File:** `cron-config.txt` (Saved separately)
* **Entry:** Configured to run the script every five minutes.
    ```bash
    */5 * * * * /usr/local/bin/system_report.sh >> /var/log/system_report.log
    ```

### Deliverables Proof

* **Screenshot:** `Screenshot 2025-11-21 170211.png` (Shows multiple log entries in `/var/log/system_report.log` confirming the cron job execution).

---

## ☁️ Part 4: AWS Integration

The generated log file was pushed to CloudWatch using the AWS CLI.

### Integration Steps & Commands

1.  **Log Group and Stream Creation:**
    ```bash
    aws logs create-log-group --log-group-name /devops/intern-metrics
    aws logs create-log-stream --log-group-name /devops/intern-metrics --log-stream-name ubuntu-instance-stream
    ```

2.  **Log Data Preparation and Upload:** The raw log file was first processed into a valid JSON array format required by CloudWatch, and then uploaded.

    **Preparation Command (to create `/tmp/log_events.json`):**
    ```bash
    sudo awk 'BEGIN{ORS="";print "[";first = 1} {gsub("\"","\\\"");if (!first) {print ","}printf("{\"timestamp\":%d000,\"message\":\"%s\"}", systime(), $0);first = 0} END { print "]"}' /var/log/system_report.log > /tmp/log_events.json
    ```

    **Upload Command:**
    ```bash
    aws logs put-log-events \
      --log-group-name /devops/intern-metrics \
      --log-stream-name ubuntu-instance-stream \
      --log-events file:///tmp/log_events.json
    ```

### Deliverable Proof

* **Screenshot:** `Screenshot 2025-11-21 171646.png` (Shows the log data successfully received and visible within the `/devops/intern-metrics/ubuntu-instance-stream` Log Stream in the AWS CloudWatch Console).

---

## 🧹 Part 5: Cleanup

The EC2 instance was **terminated** immediately upon completion of all assignment tasks to prevent unauthorized charges.

### Submission Files

The final submission package includes:
* `README.md` (This file)
* `system_report.sh`
* `cron-config.txt`
* All required, clearly labeled screenshots.