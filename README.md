# FUFARM Home Assistant

Home Assistant Hydroponics setup using Docker.

## Add Tapo Webcam Integration

1. Turn on cam (reset with pin if necessary) and connect to hotspot TAPO_CAM_XXXX with phone
2. Setup cam and connect it to the farm wifi hotspot
3. Give the camera a fixed IP in the AP or Raspberry Pi.
4. Create a camera account in the app: **Camera Settings > Advanced Settings > Camera Account**
7. Add integration **TP-Link Smart Home** and add the camera

## Setup backups

- Settings -> System -> Backups
- Create automatic backups into the directory `config/backups`
- Install rclone `sudo apt-get install rclone`
- Congigure rclone to sync backups to S3 storage e.g. `~/.config/rclone/rclone.conf`:

  ```[katapault]
  type = s3
  provider = Other
  access_key_id = XXXX
  secret_access_key = YYYYY
  endpoint = uk-lon-1.katapultobjects.com:443
  ```

- Use cron to configure rclone to sync backups to external repository `contab -e`

  ```# m h  dom mon dow   command
  MAILTO="it@farmurban.co.uk"
  0 5 * * * rclone sync --s3-no-check-bucket  /opt/home-assistant/config/backups katapault:fu-backups/farmpi
  ```

## Notes on setting up a VM

https://community.home-assistant.io/t/guide-home-assistant-on-apple-silicon-mac-using-ha-os-aarch64-image/444785

Site can be accessed at: http://homeassistant.local:8123/
