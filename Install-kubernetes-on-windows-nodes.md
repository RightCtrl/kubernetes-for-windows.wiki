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

## windows/kubernetes-node

<pre>
---
#kubernetes_package_url: "https://dl.k8s.io/v1.9.3/kubernetes-node-windows-amd64.tar.gz"
kubernetes_package_url: "https://dl.k8s.io/v1.10.0/kubernetes-node-windows-amd64.tar.gz" 
kubernetes_installation_path: "C:/k/"

kubelet_log_path: "C:/var/log/"
kubelet_service_name: kubelet

kube_proxy_log_path: "C:/var/log/"
kube_proxy_service_name: kube-proxy

download_temp_path: "C:/Temp/"
unzip_temp_path: "C:/Temp/kubernetes/"

kubernetes_config_path: "C:/etc/kubernetes/kubelet.conf"
kubernetes_pod_network_cidr: "10.244.0.0/16"
kubernetes_cluster_dns: "10.96.0.10"
kubernetes_cluster_domain: "cluster.local"

docker_images_repo_path: "C:/Images"
</pre>

<pre>

  - name: Copy image files
    win_copy:
      src: "{{ item }}"
      dest: "{{ docker_images_repo_path }}/kubernetes-windows-pause/{{ item }}"
    with_items:
      - Dockerfile
      - pause.ps1

  - name: Build windows pause docker image
    win_shell: "docker build -t kubeletwin/pause ."
    args:
      chdir: "{{ docker_images_repo_path }}/kubernetes-windows-pause"

</pre>

<pre>

- name: Download kubernetes build
  win_get_url:
    url: "{{ kubernetes_package_url }}"
    dest: "{{ download_temp_path }}/kubernetes.tar.gz"
    force: yes

- name: Ensure that kubernetes installation directory exists
  win_file:
    path: "{{ kubernetes_installation_path }}"
    state: directory
    recurse: yes

- name: Copy kubernetes to destination directory
  win_copy:
    remote_src: yes
    src: "{{ unzip_temp_path }}/kubernetes/node/bin/"
    dest: "{{ kubernetes_installation_path }}"

- name: Delete temporary unzip directory
  win_file:
    path: "{{ unzip_temp_path }}"
    state: absent
    recurse: yes

- name: Ensure that kubernetes is in PATH environment variable
  win_path:
    elements: "{{ kubernetes_installation_path }}"
    scope: machine
    state: present

- name: Ensure that etc directory is present
  win_file:
    path: "C:/etc"
    state: directory
    recurse: yes
    
- name: Set environment variable for kubernetes node name
  win_environment:
    state: present
    name: KUBERNETES_NODE_NAME
    value: "{{ kubernetes_node_hostname }}"
    level: machine

</pre>

<pre>

- name: Install kubelet service
  block:
    - name: Copy kubelet daemon file
      win_template:
        src: kubelet-daemon.ps1.j2
        dest: "{{ kubernetes_installation_path }}/kubelet-daemon.ps1"

    - name: Ensure that kubelet log directory exists
      win_file:
        path: "{{ kubelet_log_path }}"
        state: directory
        recurse: yes

    - name: Create kubelet service
      win_nssm:
        name: "{{ kubelet_service_name }}"
        application: "C:\\Windows\\System32\\WindowsPowerShell\\v1.0\\powershell.exe"
        app_parameters_free_form: "-ExecutionPolicy Bypass -Noninteractive -File '{{ kubernetes_installation_path }}/kubelet-daemon.ps1'"
        stdout_file: "{{ kubelet_log_path }}/{{ kubelet_service_name }}-stdout.log"
        stderr_file: "{{ kubelet_log_path }}/{{ kubelet_service_name }}-stderr.log"
        state: present
        start_mode: auto
        dependencies: docker
</pre>

<pre>

- name: Install kube-proxy service
  block:
    - name: Copy kube-proxy daemon file
      win_template:
        src: kube-proxy-daemon.ps1.j2
        dest: "{{ kubernetes_installation_path }}/kube-proxy-daemon.ps1"

    - name: Ensure that kube-proxy log directory exists
      win_file:
        path: "{{ kube_proxy_log_path }}"
        state: directory
        recurse: yes
     
    - name: Create kube-proxy service
      win_nssm:
        name: "{{ kube_proxy_service_name }}"
        application: "C:\\Windows\\System32\\WindowsPowerShell\\v1.0\\powershell.exe"
        app_parameters_free_form: "-ExecutionPolicy Bypass -Noninteractive -File '{{ kubernetes_installation_path }}/kube-proxy-daemon.ps1'"
        stdout_file: "{{ kube_proxy_log_path }}/{{ kube_proxy_service_name }}-stdout.log"
        stderr_file: "{{ kube_proxy_log_path }}/{{ kube_proxy_service_name }}-stderr.log"
        state: present
        start_mode: auto
        #dependencies: kubelet,docker  # latest NSSM throws a lot of errors when used with ansible and multiple dependencies

</pre>

## windows/flannel

<pre>
---
flannel_package_url: "https://github.com/ptylenda/flannel/releases/download/v0.10.0-win-hostgw-fix/flannel-v0.10.0-windows-amd64.tar.gz"
flannel_installation_path: "C:/k/"
flannel_config_path: "C:/etc/kube-flannel/"  # This is the recommended directory - flanneld will automatically load configuration
flannel_log_path: "C:/var/log/"
flannel_service_name: flanneld

download_temp_path: "C:/Temp/"
unzip_temp_path: "C:/Temp/flannel/"

kubernetes_pod_network_cidr: "10.244.0.0/16"
kubernetes_config_path: "C:/etc/kubernetes/kubelet.conf"
</pre>

<pre>

- name: Download flannel package with host-gw support
  win_get_url:
    url: "{{ flannel_package_url }}"
    dest: "{{ download_temp_path }}/flannel.tar.gz"
    force: yes
  tags: cni

- name: Copy flannel to destination directory
  win_copy:
    remote_src: yes
    src: "{{ unzip_temp_path }}"
    dest: "{{ flannel_installation_path }}"
  tags: cni

- name: Ensure that flannel is in PATH environment variable
  win_path:
    elements: "{{ flannel_installation_path }}"
    scope: machine
    state: present
  tags: cni

</pre>

<pre>

- name: Install flannel service
  block:
    - name: Copy flannel daemon file
      win_template:
        src: flannel-daemon.ps1.j2
        dest: "{{ flannel_installation_path }}/flannel-daemon.ps1"
</pre>
