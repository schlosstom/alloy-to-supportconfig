# Grafana Alloy Supportconfig Integration

## DRAFT !!!


A lightweight, database-free solution to buffer system metrics on SLES and visualize them using a self-contained Grafana dashboard.

## SLES Client Setup

1.  **Install/Configure Alloy:**
    Ensure Grafana Alloy is installed. Configure the pipeline using `client/etc/alloy/supportconfig.alloy`.
2.  **Stability Override:**
    Copy `client/etc/systemd/system/alloy.service.d/override.conf` to `/etc/systemd/system/alloy.service.d/override.conf`.
3.  **Buffer Directory:**
    Create the log directory:
    ```bash
    sudo mkdir -p /var/log/alloy-metrics
    sudo chown alloy:alloy /var/log/alloy-metrics
    ```
4.  **Validate & Start:**
    ```bash
    sudo alloy validate --stability.level=public-preview /etc/alloy/
    sudo systemctl daemon-reload
    sudo systemctl restart alloy
    ```
5.  **Install Plugin:**
    Copy `client/usr/lib/supportconfig/plugins/alloy_metrics` to `/usr/lib/supportconfig/plugins/alloy_metrics` and ensure it is executable:
    ```bash
    sudo chmod +x /usr/lib/supportconfig/plugins/alloy_metrics
    ```
6.  **Test:**
    Run the plugin manually to test (default lookback is 120 minutes):
    ```bash
    ALLOY_MINUTES=120 sudo /usr/lib/supportconfig/plugins/alloy_metrics
    ```

## Support Workstation Setup

1.  **Build Analyzer:**
    ```bash
    docker build -t supportconfig-grafana:latest ./analyzer
    ```
2.  **Run:**
    ```bash
    docker run -d -p 3000:3000 --name supportconfig-grafana supportconfig-grafana:latest
    ```
3.  **Visualize:**
    - Open Grafana at `http://localhost:3000`.
    - Open the "Supportconfig Alloy Metrics" dashboard.
    - Paste the content of `plugin-alloy_metrics.txt` (from the supportconfig bundle) into the `${csv_data}` textbox variable.
    - Click "Zoom to data" in the time picker to visualize the metrics.
