## Timing

<p align="center">
  <img height="500" src="https://github.com/user-attachments/assets/a60862ec-f0e3-4e75-ab8b-b858bcc0a823">
</p>

## Packet Types

|Name|Responses|Direction|Description|
|-|-|-|-|
|HandshakeStart|HandshakeEnd|uplink|start the session|
|HandshakeEnd|n/a|downlink|end of handshake, (insert data here)
|SensorValues|n/a|uplink|...

# Annex

## Diagram source
```puml
' Applicaton-Layer Protocol: uplink-first mode
@startuml

skinparam dpi 300

== Handshake phase ==
"Sensor x" ->  Gateway : <b>HandshakeStart</b> packet
alt
  "Sensor x" <-- Gateway : <b>HandshakeEnd</b> packet
else timeout
  "Sensor x" --x Gateway : (full reconnect)
end

...

== Uplink phase ==
loop
  "Sensor x" ->  Gateway : any uplink message
  alt success, no response
    "Sensor x" <-- Gateway : <b>Ack</b> packet
  else success, has response
    "Sensor x" <-- Gateway : correspoding response
  else timeout
    "Sensor x" --x Gateway : (full reconnect)
  end
end
@enduml
```