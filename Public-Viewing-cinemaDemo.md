

## Stream via RTMP using Livekit ingress
* Download livekit-cli

### List existing ingests
```sh
livekit-cli.exe list-ingress --api-secret 9fUchfZ0R48ofds3FPcZskTebWAH1lfu1fjxkSFy5wfM --api-key APITKsecdfrhG4 --url wss://xrevent.livekit.cloud
```

### Create new ingest

To create a new ingress, you need to create a configuration .json file, which needs to be referenced in the cli command below. E.g.

```sh
{ \
    "name": "XRevent Broadcaster",
    "room_name": "GasStation", 
    "participant_identity": "user-05a0c160", 
    "participant_name": "user-05a0c160" 
}
```

```sh
livekit-cli.exe create-ingress --api-secret 9fUchfZ0R48opvc3FPcZskTebWAH1lfu1fjxkSFy5wfM --api-key APITKsecHQHrhG4 --url wss://xrevent.livekit.cloud --request xringress.json
```

### Delete ingest
```sh
livekit-cli.exe delete-ingress --api-secret 9fUchfZ0R48opvc3FPcZskTebWAH1lfu1fjxkSFy5wfM --api-key APITKsecHQHrhG4 --url wss://xrevent.livekit.cloud --id IN_M7R42wMjeF6t
```