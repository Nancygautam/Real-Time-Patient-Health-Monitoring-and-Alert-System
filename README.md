# Real-Time-Patient-Health-Monitoring-and-Alert-System
// patient_monitor.ino
File 1 — Arduino sketch (patient_monitor.ino)

// Simple BPM calculation using threshold crossing (very basic)
unsigned long beatCountStart = 0;
int beats = 0;
int bpm = 0;


void setup() {
Serial.begin(115200);
// Allow time for serial terminal
delay(1000);
}


void loop() {
// Read pulse sensor
signal = analogRead(PULSE_PIN);


// Detect rising edge above threshold
if (signal > threshold) {
unsigned long now = millis();
if (now - lastBeat > 300) { // debounce; ignore beats <300ms (~200bpm)
lastBeat = now;
beats++;
if (beatCountStart == 0) beatCountStart = now;
}
}


// Every 2 seconds calculate BPM
unsigned long now = millis();
if (beatCountStart != 0 && now - beatCountStart >= 2000) {
float minutes = (now - beatCountStart) / 60000.0; // minutes covered
if (minutes > 0) {
bpm = round(beats / minutes);
}
// reset counters
beatCountStart = 0;
beats = 0;
}


// Read BP analog and convert to systolic/diastolic (prototype mapping)
int rawBP = analogRead(BP_PIN);
// Convert raw 0-1023 to pressure mmHg range (20 - 200 mmHg) as a simple scale
float pressure = map(rawBP, 0, 1023, 20, 200);
// Derive a fake systolic/diastolic from pressure for demo
int bp_sys = int(pressure);
int bp_dia = int(max(pressure - 40, 40.0));


// Build a simple JSON string
String json = "{";
json += "\"bpm\":" + String(bpm) + ",";
json += "\"bp_sys\":" + String(bp_sys) + ",";
json += "\"bp_dia\":" + String(bp_dia) ;
json += "}";


Serial.println(json);


# server.py


File 2 — Python backend (server.py)

def monitor_serial():
try:
ser = serial.Serial(SERIAL_PORT, BAUD, timeout=1)
except Exception as e:
print('Could not open serial port:', e)
return


while True:
line = ser.readline().decode('utf-8', errors='ignore').strip()
if not line:
continue
try:
data = json.loads(line)
except Exception as e:
# Not JSON, skip
continue


bpm = data.get('bpm')
bp_sys = data.get('bp_sys')
bp_dia = data.get('bp_dia')


# Check alerts
alerts = []
if bpm is not None:
if bpm >= ALERT_BPM_HIGH:
alerts.append(f'High heart rate: {bpm} BPM')
if bpm <= ALERT_BPM_LOW:
alerts.append(f'Low heart rate: {bpm} BPM')
if bp_sys is not None and bp_dia is not None:
if bp_sys >= ALERT_BP_SYS_HIGH or bp_dia >= ALERT_BP_DIA_HIGH:
alerts.append(f'High blood pressure: {bp_sys}/{bp_dia} mmHg')
if bp_sys <= ALERT_BP_SYS_LOW or bp_dia <= ALERT_BP_DIA_LOW:
alerts.append(f'Low blood pressure: {bp_sys}/{bp_dia} mmHg')


payload = {
'bpm': bpm,
'bp_sys': bp_sys,
'bp_dia': bp_dia,
'alerts': alerts
}


# Emit to dashboard
socketio.emit('telemetry', payload)


# If alerts, send email (or hook Twilio/SMS)
if alerts:
subject = 'Patient Alert: ' + ' / '.join([a.split(':')[0] for a in alerts])
body = '\n'.join(alerts)
send_email_alert(subject, body)


time.sleep(0.1)


@app.route('/')
def index():
return render_template('index.html')


if __name__ == '__main__':
# Start serial monitor thread
t = threading.Thread(target=monitor_serial, daemon=True)
t.start()
# Run server
socketio.run(app, host='0.0.0.0', port=5000)\

File 3 — Dashboard (templates/index.html)

<!doctype html>
<html>
<head>
<meta charset="utf-8" />
<title>Patient Monitor</title>
<script src="https://cdn.socket.io/4.5.4/socket.io.min.js"></script>
<style>
body { font-family: Arial, sans-serif; padding: 20px }
.card { border-radius: 8px; padding: 16px; box-shadow: 0 2px 6px rgba(0,0,0,0.12); margin-bottom: 12px }
.alert { background: #ffdddd; color: #770000 }
.ok { background: #ddffdd; color: #004400 }
.big { font-size: 48px }
</style>
</head>
<body>
<h2>Real-time Patient Monitor</h2>
<div id="bpm" class="card">Heart Rate: <span class="big">--</span> BPM</div>
<div id="bp" class="card">Blood Pressure: <span class="big">--/--</span> mmHg</div>
<div id="alerts" class="card">Alerts: <ul id="alist"></ul></div>


<script>
const socket = io();
const bpmDiv = document.getElementById('bpm');
const bpDiv = document.getElementById('bp');
const alist = document.getElementById('alist');


socket.on('telemetry', (data) => {
const bpm = data.bpm || '--';
const bp_sys = data.bp_sys || '--';
const bp_dia = data.bp_dia || '--';
const alerts = data.alerts || [];


bpmDiv.querySelector('.big').innerText = bpm;
bpDiv.querySelector('.big').innerText = bp_sys + '/' + bp_dia;


// Render alerts
alist.innerHTML = '';
if (alerts.length === 0) {
const li = document.createElement('li');
li.innerText = 'No alerts';
alist.appendChild(li);
document.getElementById('alerts').className = 'card ok';
} else {
alerts.forEach(a => {
const li = document.createElement('li');
li.innerText = a;
alist.appendChild(li);
});
document.getElementById('alerts').className = 'card alert';
// Optionally play beep
try {
const beep = new Audio('data:audio/wav;base64,UklGRiQAAABXQVZFZm10IBAAAAABAAEAESsAACJWAAACABAAZGF0YQAAAAA=');
beep.play();
} catch(e){}
}
});
</script>
</body>
</html>


delay(200); // 5 readings/sec
