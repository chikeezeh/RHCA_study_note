1. ##### Git — merge + revert (15 min)
Fresh clone to /tmp/mockx-clone/ansible-lab. Branch mockx. mockx.txt with exactly mockx 2026-11-30, commit. Merge --no-ff onto main. Then git revert -m 1 the merge. Verify the file is gone and the log shows the revert. Delete the branch.

<details>

<summary>Click to open solution</summary>

Steps to solve:
```shell
cd /tmp/mockx-clone/
git clone <url>
git switch -c mockx
echo "mockx 2026-11-30 > mockx.txt"
git add .
git commit -m " added mockx.txt file"
git switch main
git merge --no-ff mockx main
git revert -m 1 <last commit hash>
git branch -d mockx
``` 

</details>


2. ##### Inventory precedence (15 min)
mockx_env = group-value in group_vars/web/config.yml, host-value in host_vars/frontend-1/app.yml. Debug: frontend-1 host-value, frontend-2 group-value. Then -e mockx_env=extra-value wins on both. Revert both files with git checkout.

<details>

<summary>Click to open solution</summary>

Steps to solve:

```shell
echo "mockx_env: group-value" >> group_vars/web/config.yml
echo "mockx_env: host-value" >> host_vars/frontend-1/app.yml
ansible web -m debug -a "var=mockx_env"
ansible web -m debug -a "var=mockx_env" -e mockx_env=extra-value
git checkout -- group_vars/web/config.yml
git checkout -- host_vars/frontend-1/app.yml
```

</details>

3. ##### Filters, lookups, template (20 min)

Playbook mock2-filters.yml, hosts web, gather_facts: false. Data: cache {6379, true, prod}, queue {5672, true, prod}, search {9200, false, prod}, metrics {9090, true, dev}. Template templates/mock2-apps.j2 → /tmp/mock2-apps.conf: one line per enabled prod service name:port, then count:N, then seed: + 12-char ascii-letters password lookup. Pass bar: exactly cache:6379, queue:5672, count:2, seed: + 12 ascii letters.

<details>

<summary>Click to open solution</summary>

Content of playbook `mock2-filters.yml`

```yaml
---
- name: Task 3
  hosts: web
  gather_facts: false
  vars:
    mock2_services:
      cache:   {port: 6379, enabled: true,  env: prod}
      queue:   {port: 5672, enabled: true,  env: prod}
      search: {port: 9200, enabled: false, env: prod}
      metrics:    {port: 9090, enabled: true,  env: dev}
  tasks:
  - name: Create a config file
    template:
      src: templates/mock2-apps.j2
      dest: /tmp/mock2-apps.conf

```

Content of template file: `templates/mock2-apps.j2`

```jinja2

{% set enabled_prod_service = mock2_services | dict2items | selectattr('value.enabled','equalto', true) | selectattr('value.env','equalto','prod') | list %}
{% for item in enabled_prod_service %}
{{ item.key }}:{{ item.value.port }}
{% endfor %}
count:{{ enabled_prod_service | length }}
seed:{{lookup('password', '/dev/null length=12 chars=ascii_letters')}}

```

</details>

4. ##### Delegation + run_once (15 min)
Playbook mock2-delegate.yml. Loop over groups['web'], delegate_to: tower, run_once: true, throttle: 1. Write each web host as inventory_hostname:ansible_host to /tmp/mock2-report.txt on tower. Pass bar: exactly frontend-1:vm1 and frontend-2:vm2.

<details>

<summary>Click to open solution</summary>

Content for `mock2-delegate.yml`:

```yaml
---
- name: Delegate and run_once
  hosts: web
  tasks:
  - name: Write to a file
    ansible.builtin.lineinfile:
        create: yes
        line: "{{ item }}:{{ hostvars[item]['ansible_host']}}"
        path: /tmp/mock2-report.txt
    run_once: true
    delegate_to: tower
    throttle: 1
    loop: "{{ groups['web']}}"

```

</details>

5. ##### Error handling (15 min)
Playbook mock2-block.yml on localhost. Block tries dnf install mock2-not-real. Rescue writes /tmp/mock2-rescue.txt containing exactly rescued. Always writes /tmp/mock2-always.txt containing exactly always ran.

<details>

<summary>Click to open solution</summary>

Content of playbook.

```yaml
---
- name: Error handling
  hosts: localhost
  become: true
  tasks:
  - name: Install block
    block:
    - name: Installing a package
      dnf:
        name: mock2-not-real
        state: latest
    rescue:
    - name: Run if main task fails
      copy:
        content: rescued
        dest: /tmp/mock2-rescue.txt
    always:
    - name: Will always run
      copy:
        content: always ran
        dest: /tmp/mock2-always.txt

```

</details>

1. Collections in a controller job (20 min)
Playbook mock2-collections.yml. community.general.ini_file by FQCN writes [drinks] beverage=mock2 juice to /tmp/mock2-bev.txt on web hosts. community.crypto.openssh_keypair by FQCN creates /tmp/mock2-id_rsa (rsa, 2048) on vm3. Run from NEW job template mock2-collections (inventory lab, project AAP drill project, credential ansible_user) — not CLI, and don't run it via CLI first. Commit + push before launching. Verify both artifacts.

1. Controller project + update-on-launch (15 min)
Playbook mock2-ping.yml, hosts all, debug mock2 v1. Project mock2-proj (Git, chikeezeh/ansible-lab, update revision on launch). Template mock2-template (inventory lab, project mock2-proj, playbook mock2-ping.yml, credential ansible_user). Run → mock2 v1. Change to mock2 v2, commit + push, re-run the SAME template → mock2 v2.

1. Constructed + smart inventory (15 min)
Constructed mock2-constructed (input lab, group mock2_frontend = inventory_hostname.startswith('frontend'), compose mock2_tier='frontend'). Smart mock2-smart (filter name__startswith=frontend). Run a job (mock2-ping.yml) on EACH — both on exactly frontend-1 + frontend-2.

1. Workflow — approval + both branches (20 min)
Playbooks mock2-mainflow.yml (fail task with when: mock2_fail | default(false) | bool), mock2-trueflow.yml, mock2-failflow.yml. Workflow mock2-workflow with the approval node FIRST, then mainflow, then on success → trueflow and on fail → failflow. Failure path (mock2_fail=true): failflow runs, trueflow skipped. Success path (mock2_fail=false): trueflow runs, failflow skipped. Both workflow jobs Success.

1.  Schedule + notification (15 min)
One-time schedule mock2-once on mock2-template, firing 5 minutes from creation. Attach webhook notifier drill-webhook to mock2-template (Start/Success/Failure on). Run mock2-template NOW — prove a payload lands in the listener log. Check the scheduled run fired before the write-up.

1.  Execution environment (15 min)
Playbook mock2-ee.yml using community.general.ini_file by FQCN (baked into lab-ee:2.0) writing [mock2] key=value to /tmp/mock2-ee.txt on the web hosts. Job template mock2-ee (inventory lab, project AAP drill project, EE labdrill). Run it — Success, artifact on vm1, and the job output shows NO runtime collection-install step.

1.  Vault + survey capstone (15 min)
Playbook mock2-cap.yml writes the survey answers + the vaulted value to /tmp/mock2-cap.txt on all hosts, using the existing vault-encrypted variable file. Job template mock2-cap (inventory lab, project AAP drill project, credential lab-vault, survey: required text mock2_env default staging + required multiple-choice mock2_choice alpha/beta). Launch with prod / beta — the file must contain prod, beta, and atest.

1.  Automation hub — publish (15 min)
In the webtools collection source, bump galaxy.yml to 1.3.0, add file mock2-note.txt containing mock2 2026-11-27, rebuild the tarball, publish to the private hub. Hub UI must show webtools 1.3.0.
