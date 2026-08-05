# TOROOC manifest

TOROOC 제품 Yocto 빌드용 repo manifest.

## C6490P — LIKU FACE LIFT

rubikpi BSP(QLI.1.6 / qim-product-sdk 2.1.1) 기반. meta-torooc / meta-ros / meta-mingw 추가.

```bash
repo init -u git@github.com:torooc/manifest.git --depth=1 --no-tags -b main -m c6490p-liku-facelift-v1.0.xml
repo sync -c --no-clone-bundle -j$(nproc)
```

- `rubikpi-6.6.97-QLI.1.6-Ver.1.3_qim-product-sdk-2.1.1.xml` — rubikpi BSP 원본 manifest (include 대상)
- `c6490p-liku-facelift-v1.0.xml` — 제품 manifest (위를 include + torooc 확장)

## 빌드 환경 (도커)

빌드는 전용 도커 컨테이너 `torooc/c6490p:yocto-scarthgap` 안에서 수행한다
(호스트 환경 차이 제거). `repo sync` 후 도커 구성은 `layers/meta-torooc/docker/`
에 있다(이 저장소에 함께 배포되므로 별도 다운로드 불필요).

```bash
# 최초 1회 — 빌드 이미지 생성
docker build -t torooc/c6490p:yocto-scarthgap layers/meta-torooc/docker/

# 컨테이너 진입 (호스트 사용자로 매핑, 워크스페이스 마운트)
layers/meta-torooc/docker/run.sh
```

- 컨테이너는 호스트 사용자(uid/gid/home)를 그대로 매핑해 빌드 산출물 소유권이
  호스트 사용자로 유지된다. 어느 사용자든 추가 설정 없이 사용 가능.
- 워크스페이스가 `$HOME/ws` 가 아니면 `WS_DIR` 로 지정한다:
  `WS_DIR=<경로> layers/meta-torooc/docker/run.sh`
- 상세는 `layers/meta-torooc/docker/README.md` 참조.
