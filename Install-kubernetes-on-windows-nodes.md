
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
ansible\roles\windows\common\defaults\main.yml
<pre>
nssm_version: 2.24.101.20180116
git_version: 2.16.1.4
openssh_version: 1.0.0.20180202
7zip_version: 18.1
pswindowsupdate_version: 1.5.1
notepadplusplus_version: 7.5.5
vim_version: 8.0.604

microsoft_sdn_repo_path: "C:/SDN"
</pre>

<pre>
- name: Ensure that Microsoft SDN directory exists
  win_file:
    path: "{{ microsoft_sdn_repo_path }}"
    state: directory
  register: microsoft_sdn_dir_state

- name: Clone Microsoft SDN repository with helper scripts
  win_shell: "git clone https://github.com/Microsoft/SDN.git ."
  args:
    chdir: "{{ microsoft_sdn_repo_path }}"
  when: microsoft_sdn_dir_state.changed
</pre>

<pre>
- name: Install windows updates
  win_updates:
    category_names:
      - Application
      - Connectors
      - DefinitionUpdates
      - DeveloperKits
      - FeaturePacks
      - Guidance
      - ServicePacks
      - Tools
      - UpdateRollups
      - CriticalUpdates
      - SecurityUpdates
      - Updates
  register: update_state
</pre>