You can persist Cromwell and this service by creating systemd services.

In this example, the cromwell and womtool JARS have been downloaded to `/usr/local/bin`, and the cromwell-service repository has been cloned in `/home/cromwell`.

## Virtualenv
Create a Python 3 virtualenv in the repo directory.
```bash
cd /home/cromwell/cromwell-service
python3 -m venv venv
```

## Wrappers
*This step is not necessary, but it makes things nice.*
Create two files in `/usr/local/bin`, `cromwell-server` and `cromwell-frontend`, and set them to executable (`sudo chmod +x cromwell-server cromwell-frontend`).

### Cromwell server script
`cromwell-server`:
```bash
#!/usr/bin/env bash
java -Dconfig.file=/etc/cromwell.conf -jar /usr/local/bin/cromwell-45.jar server
```

### Cromwell frontend script
`cromwell-frontend`:
```bash
#!/usr/bin/env bash
export DB_URI="postgresql+psycopg2://cromwell:7u8oqadixrxmIhfgKWXDTDPz0AJVxCJX@localhost:5432/cromwell_frontend"
export WORKFLOW_DEFINITION_DIR="/home/cromwell/workflows"
export SECRET="KIZXUxGPusmR48vD8Eni5KcfJX91iDju"
uwsgi --ini /home/cromwell/cromwell-frontend/uwsgi_socket.ini -H /home/cromwell/cromwell-frontend/venv
```

## Systemd Service files
Create two files in `/etc/systemd/system`, `cromwell.service` and `cromwell-frontend.service`.

### Cromwell server service
`cromwell.service`:
```systemd
[Unit]
Description=Cromwell job server
After=syslog.target

[Service]
SyslogIdentifier=Cromwell
WorkingDirectory=/localhome/cromwell
ExecStart=/usr/local/bin/cromwell-server
User=darwin
Type=simple

[Install]
WantedBy=multi-user.target
```
### Cromwell frontend service
`cromwell-frontend.service`
```systemd
[Unit]
Description=Cromwell job server frontend
After=syslog.target

[Service]
SyslogIdentifier=Cromwell Frontend
WorkingDirectory=/localhome/cromwell
ExecStart=/usr/local/bin/cromwell-frontend
User=darwin
Type=simple

[Install]
WantedBy=multi-user.target
```

### Enable the services
```bash
sudo systemctl enable cromwell.service
sudo systemctl enable cromwell-frontend.service
```