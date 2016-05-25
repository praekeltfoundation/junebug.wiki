```
{
  "type": "smpp",
  "label": "Nice Name",
  "amqp_queue": "queue_name",
  "config": {
      "twisted_endpoint": "tcp:host=REPLACE_IPADDRESS:port=REPLACE_PORT",
      "registered_delivery": 1,
      "throttle_delay": 3,
      "mt_tps": 7,
      "system_id": "REPLACE_USERNAME",
      "password": "REPLACE_PASSWORD",
      "redis_manager": {
        "host": "FQDN.EXAMPLE.ORG",
        "db": 0,
        "port": 6379,
        "key_prefix": "smpp.REPLACE_PROVIDER_smpp"
      }
    }
  }
}
```