#### Python script to start a Webhook listener.

```shell
nohup python3 -c '
import http.server

class H(http.server.BaseHTTPRequestHandler):
    def do_POST(self):
        length = int(self.headers.get("Content-Length", 0))
        body = self.rfile.read(length).decode("utf-8", errors="replace")
        with open("/tmp/webhook.log", "a") as f:
            f.write(f"\n--- Webhook received at {self.date_time_string()} ---\n")
            f.write(f"Headers:\n{self.headers}\nPayload:\n{body}\n")
        self.send_response(200)
        self.end_headers()
        self.wfile.write(b"OK\n")

http.server.HTTPServer(("0.0.0.0", 8888), H).serve_forever()
' >/tmp/webhook_server.log 2>&1 &
```

#### Jinja2 template for looping, and setting variables.

```jinja2

{% set enabled_prod_services = mock1_services | dict2items | selectattr('value.enabled','equalto',true) | selectattr('value.tier','equalto','prod') %}
{% for item in enabled_prod_services %}
{{ item.key }}:{{ item.value.port }}
{% endfor %}
count:{{ enabled_prod_services | length }}
seed:{{ lookup('password', '/dev/null length=12 chars=ascii_letters') }}

## another example.

{% for name, cidr in nets.items() %}
{% set parts = cidr | split('/') %}
{{ name }}:{{ parts[0] }}/{{ parts[1] }}
{% endfor %}
seed:{{ lookup('password', '/dev/null length=12 chars=ascii_letters') }}

```

#### Plugins usage, filter (selectattr), map

```yaml
# turn a dict to a iter, and filter based on a value
loop: "{{ services | dict2items | selectattr('value.enabled','equalto',true) | selectattr('value.tier', 'equalto', 'prod') }}"

# grab only a value in a dictionary after filtering with another value.

- name: set a fact
    set_fact:
      enabled_ports: "{{ services | dict2items | selectattr('value.enabled','equalto',true) | map(attribute='value.port') | list}}"


```

