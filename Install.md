# influx telegraf grafana installation
[install-grafana-influxdb-raspberry](https://www.circuits.dk/install-grafana-influxdb-raspberry/)
<pre><code>
curl -sL https://repos.influxdata.com/influxdb.key | sudo apt-key add -
echo "deb https://repos.influxdata.com/debian stretch stable" | sudo tee /etc/apt/sources.list.d/influxdb.list
sudo apt-get update
sudo apt-get install telegraf
sudo apt-get install influxdb
sudo systemctl start influxdb
</code></pre>

# GPIO
<pre><code>
sudo apt-get install rpi.gpio
</code></pre>


# Setup service
<pre><code>
sudo nano /lib/systemd/system/pulseCounter.service
</code></pre>

<pre><code>
 [Unit]
 Description=My Sample Service
 After=multi-user.target

 [Service]
 Type=idle
 WorkingDirectory=/home/pi/projects/git/
 ExecStart=/usr/bin/python3 /home/pi/projects/git/pulseCounter.py
 User=pi
 Restart=always

 [Install]
 WantedBy=multi-user.target
</code></pre>
 
<pre><code>
sudo chmod 644 /lib/systemd/system/pulseCounter.service
sudo systemctl daemon-reload
sudo systemctl enable pulseCounter.service
sudo reboot
</code></pre>