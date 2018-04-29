## windows/common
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
## windows/docker

<pre>
---
docker_version: "17.10.0-ee-preview-3"  # "17.06.2-ee-6"
enable_linux_containers_on_windows: False
docker_service_watcher_daemon_path: "C:/ProgramData/Docker/docker-service-watcher-daemon.ps1"
docker_service_watcher_service_name: docker-service-watcher
docker_service_watcher_log_path: "C:/var/log"

docker_windowsservercore_image: "microsoft/windowsservercore:1709"  # "microsoft/windowsservercore-insider:10.0.17623.1002"
docker_nanoserver_image: "microsoft/nanoserver:1709"  # "microsoft/nanoserver-insider:10.0.17623.1002"
</pre>

<pre>
- name: Install Hyper-V with management tools
  win_shell: Install-WindowsFeature -Name Hyper-V -IncludeManagementTools -IncludeAllSubFeature

</pre>

<pre>

- name: Install required version of NuGet Package Provider
  win_shell: Install-PackageProvider -Name NuGet -MinimumVersion 2.8.5.201 -Force

- name: Install Docker PackageManagement Provider (official from Docker, not Msft)
  win_shell: Install-Module DockerProvider -Force

- name: Install docker
  win_shell: Install-Package Docker -ProviderName DockerProvider -Force -RequiredVersion "{{ docker_version }}"

</pre>

<pre>
- name: Pull windowsservercore base image from Docker Hub
  win_shell: docker pull {{ docker_windowsservercore_image }}

- name: Tag selected windowsservercore base image as latest
  win_shell: docker tag {{ docker_windowsservercore_image }} microsoft/windowsservercore:latest

- name: Pull nanoserver base image from Docker Hub
  win_shell: docker pull {{ docker_nanoserver_image }}

- name: Tag selected nanoserver base image as latest
  win_shell: docker tag {{ docker_nanoserver_image }} microsoft/nanoserver:latest
</pre>

## windows/cni

<pre>
---
cni_package_url: "https://github.com/ptylenda/plugins/releases/download/v0.7.0-rc2-win-fix/cni-plugins-amd64-v0.7.0-rc2-win-fix.tgz"
cni_installation_path: "C:/k/cni/"
cni_config_path: "C:/k/cni/config/"
download_temp_path: "C:/Temp/"
unzip_temp_path: "C:/Temp/cni/"

kubernetes_cluster_dns: "10.96.0.10"
kubernetes_cluster_domain: "cluster.local"
</pre>

<pre>
- name: Download CNI package with host-gw and flannel support on windows
  win_get_url:
    url: "{{ cni_package_url }}"
    dest: "{{ download_temp_path }}/cni.tar.gz"
    force: yes
  tags: cni
</pre>

<pre>
- name: Copy CNI plugins to destination directory
  win_copy:
    remote_src: yes
    src: "{{ unzip_temp_path }}/windows/"
    dest: "{{ cni_installation_path }}"
  tags: cni
</pre>

cni-conf.json
<pre>
{
   "name": "cbr0",
   "type": "flannel",
   "delegate": {
      "type": "win-l2bridge",
      "dns": {
          "Nameservers": [ "{{ kubernetes_cluster_dns }}" ],
          "Domain": "default.svc.{{ kubernetes_cluster_domain }}"
      }
   }
}
</pre>

<pre>
- name: Copy CNI configuration file
  win_template:
    src: cni-conf.json.j2
    dest: "{{ cni_config_path }}/cni-conf.json"
  tags: cni
</pre>