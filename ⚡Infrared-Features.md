<h1 align="center" style="color: #4A90E2; font-family: Arial, sans-serif;">
  BLEShark Nano - Infrared Control Guide 📡
</h1>

<p align="center" style="font-family: Arial, sans-serif; font-size: 18px;">
  <i>Control and customize infrared signals with your BLEShark Nano, supporting a wide range of devices with the powerful IR transceiver.</i>
</p>

## <span style="color: #E67E22;">❓ How to Use</span>

<p style="font-family: Arial, sans-serif;">
  There are many different apps dedicated for Infrared. In this guide, we will cover all of them!
</p>

<h3><strong>🌐 App #1: Universal Remote</strong></h3>

<p style="font-family: Arial, sans-serif;">
  The "Universal Remote" app is designed to provide quick access to preset infrared commands for common device functions. At the moment, it includes the popular <strong>TV-B-Gone</strong> feature, which allows you to turn off most TVs with a single click. To use this, just press [S] once under the "Universal Remote" app.
</p>

<p style="font-family: Arial, sans-serif;">
  As we continue to develop and expand the Universal Remote app, we plan to add support for additional commands and devices. Stay tuned for updates!
</p>

<h3><strong>📺 App #2: Remote</strong></h3>

<p style="font-family: Arial, sans-serif;">
  To use the remote app, open the app up, and aim your BLEShark Nano at the target device. To execute different commands, you will need to preform various shortcuts, which are listed below.
</p>

<strong>Shortcuts for Commands:</strong>
<ul style="font-family: Arial, sans-serif;">
  <li>Command #1: [L] x1</li>
  <li>Command #2: [S] x1</li>
  <li>Command #3: [R] x1</li>
  <li>Command #4: [L] x2</li>
  <li>Command #5: [S] x2</li>
  <li>Command #6: [R] x2</li>
  <li>Command #7: [L] Hold for 300ms</li>
  <li>Command #8: [R] Hold for 300ms</li>
</ul>

<p style="font-family: Arial, sans-serif;">
With the "remote" app, you can effortlessly transmit commands using shortcuts. Once you get used to these shortcuts, they will offer a significantly faster way to control your TVs, ACs, or other devices compared to the traditional "transmit" app. Instead of navigating through multiple commands, selecting options, and transmitting each signal manually, you’ll enjoy a streamlined experience that saves time and enhances convenience.
</p>

<p style="font-family: Arial, sans-serif;">
⚠️ <strong>Warning:</strong> Make sure to create the different commands using the receive app! This app won't work without any infrared commands saved to the BLEShark Nano.
</p>


<h3><strong>⬇️ App #3: Receive</strong></h3>

<p style="font-family: Arial, sans-serif;">
  The BLEShark Nano allows you to record infrared signals from remote controls and save them for future use. Here's how:
</p>
<ol style="font-family: Arial, sans-serif;">
  <li>Open the <strong>"Receive"</strong> app.</li>
  <li>Point the remote control at the BLEShark Nano's IR receiver (located at the top left corner).</li>
  <li>Press the button on the remote you want to record. The BLEShark Nano will capture the signal.</li>
  <li>Press [L] to retry, [S] to transmit the command, or [R] to save to save the command.</li>
  <li>If you press [R], you will be able to save it to any of the three remotes with the "save to remote" pop-up.</li>
  <li>You're set!</li>
</ol>

<p style="font-family: Arial, sans-serif; font-weight: bold;">
  ⚠️ <strong>Important:</strong> For the best compatibility, ensure the remote is within 20cm of the BLEShark Nano.
</p>

<h3><strong>⬆️ App #4: Transmit</strong></h3>

<p style="font-family: Arial, sans-serif;">
  The "Transmit" app allows you to send infrared commands to your devices with ease. To use this feature, open the app, aim your BLEShark Nano at the target device, and navigate through its intuitive menu system.
</p>

<p style="font-family: Arial, sans-serif;">
  Upon opening the app, you’ll see a menu displaying up to three remotes. If a remote has no saved commands, selecting it will display a message: <strong>"Nothing Found."</strong> Here’s an example of the initial menu:
</p>

<pre style="font-family: Arial, sans-serif;">
[remote1]
remote2
remote3
</pre>

<p style="font-family: Arial, sans-serif;">
  Use the following controls to navigate:
</p>
<ul style="font-family: Arial, sans-serif;">
  <li><strong>Right Button:</strong> Move down the menu</li>
  <li><strong>Left Button:</strong> Move up the menu</li>
  <li><strong>Middle Button:</strong> Select a remote</li>
</ul>

<p style="font-family: Arial, sans-serif;">
  Once you select a remote, you’ll see a second menu listing the commands saved to that remote (up to 8). Simply navigate to your desired command and press the middle button to transmit it. With this streamlined interface, you can efficiently control devices and send commands directly.
</p>

## <span style="color: #9B59B6;">📜 Custom IR Codes</span>

<p style="font-family: Arial, sans-serif;">
  Right now, we are trying to add a .ir file decoder to save any custom IR remote command on the BLEShark Nano, if you don't have the remote to begin with. Here is an example of a .ir file:
</p>

<h3 style="font-family: Arial, sans-serif;">Example .ir File (Samsung):</h3>
<pre style="font-family: Arial, sans-serif;">
Filetype: IR signals file
Version: 1
# 
name: Power
type: parsed
protocol: Samsung32
address: 07 00 00 00
command: 02 00 00 00
# 
name: Up
type: parsed
protocol: Samsung32
address: 07 00 00 00
command: 60 00 00 00
# 
name: Down
type: parsed
protocol: Samsung32
address: 07 00 00 00
command: 61 00 00 00
</pre>

## <span style="color: #27AE60;">🛠️ Infrared Control Features</span>

<p style="font-family: Arial, sans-serif;">
  The BLEShark Nano supports the following IR functions:
</p>
<ul style="font-family: Arial, sans-serif;">
  <li>Learning signals from existing remotes</li>
  <li>Sending saved or custom IR signals</li>
  <li>Scheduling IR signals for timed tasks</li>
  <li>Wide compatibility with devices (TVs, ACs, projectors, etc.)</li>
</ul>

## <span style="color: #E67E22;">🌟 Supported Protocols</span>

<p style="font-family: Arial, sans-serif;">
  The BLEShark Nano supports popular IR protocols, including:
</p>
<ul style="font-family: Arial, sans-serif;">
  <li>NEC</li>
  <li>RC5/RC6</li>
  <li>SONY</li>
  <li>Panasonic</li>
  <li>Samsung</li>
  <li>LG</li>
  <li>Custom HEX Codes</li>
</ul>
