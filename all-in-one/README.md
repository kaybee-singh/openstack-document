1. Install a RHEL 9 system with 2 interfaces.
2. Create stack user and set password.
```bash
useradd stack
passwd stack
```
3. Allow sudo access to stack user
```bash
echo "stack ALL=(root) NOPASSWD:ALL" | tee -a /etc/sudoers.d/stack
chmod 0440 /etc/sudoers.d/stack
```
4. Now login with stack user on the system and then register the system and set the 9.0 release
```bash
sudo subscription-manager register
sudo subscription-manager release --set=9.0
```
5. Enable required repos
```bash
sudo dnf install -y dnf-utils
sudo subscription-manager repos --disable=*
sudo subscription-manager repos \
--enable=rhel-9-for-x86_64-baseos-eus-rpms \
--enable=rhel-9-for-x86_64-appstream-eus-rpms \
--enable=rhel-9-for-x86_64-highavailability-eus-rpms \
--enable=openstack-17-for-rhel-9-x86_64-rpms \
--enable=fast-datapath-for-rhel-9-x86_64-rpms
```
6. Update the system and then reboot
```bash
sudo dnf update
sudo reboot
```
7. After system is started run below command
```bash
sudo dnf install -y python3-tripleoclient
```
8. Generate parameters
```bash
openstack tripleo container image prepare default --output-env-file $HOME/containers-prepare-parameters.yaml
```
