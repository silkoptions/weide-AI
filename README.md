

// Weide Project – App & ESP32 Koppeling (v1)
// Doel: end‑to‑end basis: ESP32 → API → App
// Deze Page bevat: architectuur + werkende app‑skeleton + ESP‑API contract

import { useEffect, useState } from "react";
import { Card, CardContent } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { Wifi, Cpu, Cloud } from "lucide-react";

export default function WeideDashboard() {
  const [nodes, setNodes] = useState([]);
  const [status, setStatus] = useState("offline");

  useEffect(() => {
    // MOCK – vervang door echte API
    setStatus("online");
    setNodes([
      { id: 1, name: "Weide Node 1", temp: 18.4, battery: 3.9, lastSeen: "2 min" },
      { id: 2, name: "Weide Node 2", temp: 17.9, battery: 3.7, lastSeen: "5 min" },
    ]);
  }, []);

  return (
    <div className="p-6 grid gap-6">
      <h1 className="text-2xl font-semibold">🌱 Weide Dashboard</h1>

      <div className="grid grid-cols-3 gap-4">
        <Card className="rounded-2xl shadow">
          <CardContent className="p-4 flex items-center gap-3">
            <Cpu />
            <div>
              <div className="text-sm text-muted-foreground">ESP Nodes</div>
              <div className="text-xl">{nodes.length}</div>
            </div>
          </CardContent>
        </Card>
        <Card className="rounded-2xl shadow">
          <CardContent className="p-4 flex items-center gap-3">
            <Wifi />
            <div>
              <div className="text-sm text-muted-foreground">Gateway</div>
              <div className="text-xl">{status}</div>
            </div>
          </CardContent>
        </Card>
        <Card className="rounded-2xl shadow">
          <CardContent className="p-4 flex items-center gap-3">
            <Cloud />
            <div>
              <div className="text-sm text-muted-foreground">Cloud</div>
              <div className="text-xl">Connected</div>
            </div>
          </CardContent>
        </Card>
      </div>

      <div className="grid gap-4">
        {nodes.map((n) => (
          <Card key={n.id} className="rounded-2xl shadow">
            <CardContent className="p-4 grid grid-cols-4 items-center">
              <div className="font-medium">{n.name}</div>
              <div>{n.temp} °C</div>
              <div>{n.battery} V</div>
              <div className="text-sm text-muted-foreground">{n.lastSeen} geleden</div>
            </CardContent>
          </Card>
        ))}
      </div>

      <Button className="w-fit">Node herstarten</Button>
    </div>
  );
}

/* ===============================
ARCHITECTUUR (afgesproken aanpak)
===============================

1) ESP32 (Weide Node)
- Sensors lezen
- Payload JSON maken
- Verzenden via WiFi of LoRa → Gateway

Voorbeeld payload:
{
  "node_id": 3,
  "temp": 18.4,
  "battery": 3.92,
  "rssi": -71,
  "ts": 1713360000
}

2) Gateway / Backend
OPTIE A (simpel & snel): MQTT
- Topic: weide/node/<node_id>/data
- Broker: Mosquitto

OPTIE B (HTTP API):
POST /api/data

3) Backend service
- Node.js / Python
- Valideert data
- Schrijft naar database (InfluxDB / PostgreSQL)

4) App (deze page)
- Haalt data op via REST:
  GET /api/nodes
  GET /api/node/:id
- Realtime later via WebSocket

===============================
ESP32 → API CONTRACT
===============================

HTTP POST
URL: /api/data
Headers:
  Content-Type: application/json

Body:
{
  "node_id": number,
  "temp": number,
  "battery": number,
  "signal": number,
  "timestamp": number
}

Response:
200 OK

===============================
VOLGENDE STAPPEN
===============================
✅ DEZE CODE MOET OP DE ESP32

-------------------------------
ESP32 – main.cpp (MQTT node)
-------------------------------

#include <WiFi.h>
#include <PubSubClient.h>

// ====== CONFIG ======
#define NODE_ID 1
#define WIFI_SSID "WeideNet"
#define WIFI_PASS "WACHTWOORD"
#define MQTT_HOST "192.168.1.10"
#define MQTT_PORT 1883

WiFiClient espClient;
PubSubClient mqtt(espClient);

unsigned long lastSend = 0;

void connectWiFi() {
  WiFi.begin(WIFI_SSID, WIFI_PASS);
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
  }
}

void connectMQTT() {
  while (!mqtt.connected()) {
    mqtt.connect("weide-node-" STRINGIFY(NODE_ID));
    delay(500);
  }
}

float readTemperature() {
  // tijdelijk dummy – later echte sensor
  return 18.5 + random(-5, 5) * 0.1;
}

float readBattery() {
  return 3.8; // placeholder
}

void setup() {
  Serial.begin(115200);
  connectWiFi();
  mqtt.setServer(MQTT_HOST, MQTT_PORT);
}

void loop() {
  if (!mqtt.connected()) connectMQTT();
  mqtt.loop();

  if (millis() - lastSend > 60000) { // 1x per minuut
    lastSend = millis();

    char topic[64];
    sprintf(topic, "weide/node/%d/data", NODE_ID);

    char payload[256];
    sprintf(payload,
      "{\"node_id\":%d,\"temp\":%.2f,\"battery\":%.2f,\"rssi\":%d,\"ts\":%lu}",
      NODE_ID,
      readTemperature(),
      readBattery(),
      WiFi.RSSI(),
      time(nullptr)
    );

    mqtt.publish(topic, payload);
  }
}

-------------------------------
HOE GEBRUIKEN
-------------------------------
1) Zet deze code in `src/main.cpp`
2) Pas WIFI + MQTT gegevens aan
3) Upload via PlatformIO
4) Check MQTT of data binnenkomt

Daarna koppelt de backend + app hier direct op.

Volgende uitbreidingen:
- Deep sleep
- Echte sensor drivers
- Command topic (herstart / interval)
