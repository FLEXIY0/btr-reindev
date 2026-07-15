# Домены BTR

- `btr.is-a.dev` — сайт сообщества, заявка в реестр is-a.dev.
- `mc.btr.is-a.dev` — адрес игрового сервера. Его можно зарегистрировать после одобрения родительского домена `btr.is-a.dev`.

Планируемые DNS-записи игрового адреса:

```json
{
  "owner": {
    "username": "FLEXIY0",
    "discord": "flexiy0"
  },
  "records": {
    "A": ["109.194.3.119"],
    "SRV": [
      {
        "priority": 0,
        "weight": 5,
        "port": 25565,
        "target": "mc.btr.is-a.dev"
      }
    ]
  }
}
```
