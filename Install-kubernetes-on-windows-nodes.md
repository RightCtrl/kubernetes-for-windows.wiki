
<pre>
hosts: node-windows
  vars_files:
    - vars/main.yml
  environment: "{{ env_vars|default({}) }}"
  gather_facts: no
  tasks:
    - import_role:
        name: windows/common
    - import_role:
        name: windows/docker
    - import_role:
        name: windows/cni
    - import_role:
        name: windows/kubernetes-node
    - import_role:
        name: windows/flannel
</pre>