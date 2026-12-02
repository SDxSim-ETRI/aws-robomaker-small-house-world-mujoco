# aws-robomaker-small-house-world-mujoco

[AWS RoboMaker Small House World](https://github.com/aws-robotics/aws-robomaker-small-house-world)(ros2 브랜치)를 **MuJoCo MJCF**로 변환한 실내 환경입니다.

- `small_house.xml`: 집 전체 월드 (가구 63종, 벽·바닥 포함)
- `models/<모델명>/model.xml`: 개별 가구 모델. 시각 메시와 볼록 조각으로 분할된 충돌 메시, 재계산된 관성을 포함합니다.

## 사용

단독으로 열어 보기:

```bash
pip install mujoco
python3 -m mujoco.viewer --mjcf=small_house.xml
```

로봇 MJCF에서 불러오기. `<include>`는 상대 경로로 해석되므로 이 리포를 로봇 MJCF 옆의 하위 디렉터리에 두면 됩니다.

```xml
<include file="./arenas/aws-robomaker-small-house-world-mujoco/small_house.xml" />
```

[MacSimM2-nav](https://github.com/SDxSim-ETRI/MacSimM2-nav)는 이 리포를 `husky_piper_mujoco/entity/arenas/` 아래에 git submodule로 포함합니다.

## 라이선스

MIT-0, Copyright 2019 Amazon.com, Inc. or its affiliates. 원본 라이선스 전문과 변경 내역은 [LICENSE](LICENSE)에 있습니다.
