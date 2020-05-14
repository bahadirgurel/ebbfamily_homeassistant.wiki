Değişiklik Tarihi: 30.04.2020 <br>
Sürüm: 1 <br><br>
Senaryo Bileşenleri:
1. Home Assistant script <br>
2. IFTTT applet <br>
   * WebHooks <br>
   * Dropbox <br>
3. Push2Run action

Bu senaryonun amacı, Home Assistant Genç Odası veya Salon sayfasında bir tuşa basıldığında ilgili bilgisayarı kapatmak.

# Home Assistant Script
senaryo_001:
  alias: Senaryo 001  sequence:  - data_template:      event: control_computer      value1: "{{value1}}"      value2: "{{value2}}"    service: ifttt.triggerIFTTT AppletName: Senaryo 001Integration: WebHooks-DropboxReceive a web request:    Event Name: control_computerCreate a text file:    File name: Command.txt    Content: Push2Run_{{Value1}}<br>{{Value2}}<br>    Dropbox folder path: Apps/Push2RunPush2Run ActionDescription: Senaryo 001Listen for: shut down, shutdown, sleep, stand by, standbyOpen: shutdownParameters: /h