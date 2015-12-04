Welcome to the meta-sp wiki!

meta-sp is a set of yocto-recipes running on Intel Edison, Raspberry PI, and BeagleBone Black.

meta-sp utilizes TPM module and you can get it at http://storefarm.naver.com/cubebite .

## Current status

### Intel Edison
* edison src version: edison-src-ww18-15.tgz (scheduled to update to ww25.5-15)
* verified boot - u-boot v2014.07
* TPM support - tpm_i2c_atmel, trousers, tpm-tools
* openvpn with TPM binding
* ecryptfs with TPM binding
* web management using luci from openwrt

### Raspberry PI

### Raspberry PI 2

### BeagleBone Black

# 대문
meta-sp wiki 입니다.

meta-sp는, yocto 리눅스 기반의 meta 레이어입니다. Intel Edison, Raspberry PI, and BeagleBone Black 같은 오픈소스 하드웨어 플랫폼을 지원합니다.

meta-sp가 제대로 동작하려면 TPM 모듈이 필요합니다. http://storefarm.naver.com/cubebite 에서 판매합니다. "CUBE TPM Module"을 구매하시면 됩니다. 미리 빌드한 OS 이미지는 [RaspberryPI2용 이미지](https://drive.google.com/file/d/0B-dRl8j7FAzrLWlxaEFhMjU1YU0/view?usp=sharing)에서 받을 수 있습니다.

## 현재 상태

### Intel Edison
* 인텔 에디슨의 소스 edison-src-ww18-15.tgz 와 같이 사용할 수 있습니다. 인텔 에디슨의 이후 버전이 있는데, 이건 천천히 지원하도록 하겠습니다. 자세한 내용은 다른 페이지를 참고하세요.
* verified boot - u-boot v2014.07
* TPM support - tpm_i2c_atmel, trousers, tpm-tools
* openvpn with TPM binding
* ecryptfs with TPM binding
* web management using luci from openwrt

### Raspberry PI

### Raspberry PI 2

### BeagleBone Black