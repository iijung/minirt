# miniRT

`.rt` 장면 파일에 적힌 카메라, 광원, 도형을 레이 트레이싱으로 그리고, 실행 중에 키보드와 마우스로 장면을 조작할 수 있는 프로그램이다.

42서울의 2인 팀 과제로, cub3D와 miniRT 중 하나를 골라 구현한다. cub3D는 2차원 지도를 레이캐스팅으로 그려 그 안을 돌아다니는 과제이고, miniRT는 3차원 장면을 레이 트레이싱으로 그리는 과제다. 둘 중 더 어려워 보이는 miniRT를 골랐다. 과제는 정지한 장면 한 장을 요구하지만, 여기에 cub3D처럼 실행 중에 카메라와 도형을 조작하면 곧바로 다시 그리는 실시간 렌더링을 더했다.

![bonus 장면에서 구를 선택해 옮기고, 카메라를 이동하고, 정반사와 난반사를 껐다 켜는 실행 화면](docs/demo.gif)

| 항목 | 내용 |
|---|---|
| 유형 | 42 과제 (팀) |
| 기간 | 2023.05 ~ 2023.08 |
| 인원 | 2명 |
| 언어 | C, MiniLibX |

## 과제 개요

장면 파일(`.rt`)을 인자로 받아, 그 장면을 레이 트레이싱으로 창에 그리는 과제다.

- 장면 파일에는 주변광(`A`), 카메라(`C`), 광원(`L`), 평면(`pl`), 구(`sp`), 원기둥(`cy`)을 한 줄에 하나씩 적는다. 형식이 잘못된 파일을 받으면 `Error`를 출력하고 종료해야 한다.
- 주변광, 난반사, 그림자를 구현해야 한다. `ESC`를 누르거나 창의 닫기 버튼을 누르면 정상 종료해야 한다.
- 쓸 수 있는 함수는 `open`, `close`, `read`, `write`, `printf`, `malloc`, `free`, `perror`, `strerror`, `exit`, 수학 라이브러리, MiniLibX뿐이다. 그래서 문자열 처리, 실수 파싱, 벡터 연산은 직접 작성했다.
- 42의 코딩 규칙(norm)을 지켜야 한다. 예를 들어 함수 하나는 25줄을 넘을 수 없다.
- bonus 항목인 정반사, 체커보드, 여러 개의 색 광원, 2차 곡면 도형(원뿔), 범프맵을 모두 구현했다.

## 팀 구성과 내 역할

2명이 함께 작업했다. 기능 단위로 브랜치를 나누고, 서로의 PR을 리뷰한 뒤 `develop`에 병합했다.

직접 맡은 부분은 다음과 같다.

| 담당 영역 | 한 일 | 커밋 |
|---|---|---|
| 빌드 구성 | 디렉터리별 Makefile 구조, Linux/macOS 분기, mandatory/bonus 빌드 분리 | [`a994d07`](https://github.com/iijung/minirt/commit/a994d07), [`911f3ad`](https://github.com/iijung/minirt/commit/911f3ad) |
| 장면 파일 파싱 | 요소 6종(원기둥 포함)의 `.rt` 파싱과 형식 검증, 실수 형식 규칙, 단위벡터 검사, 오류 케이스 테스트 데이터 | [`876ff59`](https://github.com/iijung/minirt/commit/876ff59), [`51b7c9c`](https://github.com/iijung/minirt/commit/51b7c9c), [`4215cd8`](https://github.com/iijung/minirt/commit/4215cd8), [`24b9730`](https://github.com/iijung/minirt/commit/24b9730) |
| 요소 구조 설계 | 모든 요소 구조체가 공통 구조체로 시작하는 상속식 구조의 초안, 요소 종류로 함수를 찾아 호출하는 handler 방식 | [`876ff59`](https://github.com/iijung/minirt/commit/876ff59), [`8177686`](https://github.com/iijung/minirt/commit/8177686) |
| 오류 위치 추적 | 함수명, 파일, 줄 번호를 호출 경로대로 출력하는 `ft_error` (`DEBUG` 빌드) | [`876ff59`](https://github.com/iijung/minirt/commit/876ff59) |
| 그래픽 라이브러리 전환 | MLX42에서 MiniLibX로 교체, 창과 이벤트 처리 재작성 | [`2f71c83`](https://github.com/iijung/minirt/commit/2f71c83) |
| 카메라와 조작 | 키보드 이동, 마우스 회전, 마우스로 오브젝트의 위치·회전·크기 변형 | [`bdd137f`](https://github.com/iijung/minirt/commit/bdd137f), [`a0de315`](https://github.com/iijung/minirt/commit/a0de315), [`cac3b03`](https://github.com/iijung/minirt/commit/cac3b03) |
| 조명 | 정반사(specular), 조명 합산 방식 수정 | [`4827d51`](https://github.com/iijung/minirt/commit/4827d51), [`d10f9af`](https://github.com/iijung/minirt/commit/d10f9af) |

팀원은 벡터 라이브러리, 평면·구·원뿔과 충돌 판정을 비롯한 도형의 주요 로직, 화면 분할 렌더링, 체커보드, 범프맵을 맡았다.

## 빌드 및 실행

```bash
make CC=clang
./miniRT data/camera_fov.rt
```

bonus 기능(정반사, 체커보드, 범프맵, 원뿔, 여러 광원)까지 포함하려면 `bonus` 타깃으로 빌드한다.

```bash
make fclean
make CC=clang bonus
./miniRT data/bonus.rt
```

`DEBUG=1`을 붙여 빌드하면 오류가 난 위치를 출력한다.

```bash
make fclean
make CC=clang DEBUG=1
./miniRT data/parse_test/rgb/invalid_range_max.rt
```

```text
Error
	at parse_rgb(file/parse_rgb.c:39):: Invalid argument
	at parse_cylinder(file/parse_cylinder.c:64)
	at _append(file/import_file.c:38)
	at _append_element(file/import_file.c:57)
	at _append_elements(file/import_file.c:79)
	at _read(file/import_file.c:111)
	at import_file(file/import_file.c:133)
	at main(miniRT.c:36)
```

- Ubuntu 24.04(WSL2)에 clang과 X11 개발 패키지(`libx11-dev`, `libxext-dev`, `libbsd-dev`)를 갖춘 환경에서 확인했다. macOS용 빌드 분기도 있다.
- gcc 13은 `-Werror=stringop-overflow` 경고로 빌드를 중단하므로 `CC=clang`을 붙여 빌드한다.
- bonus 빌드는 `data/bumpmap/`의 텍스처를 상대 경로로 읽으므로 저장소 루트에서 실행해야 한다.

장면 파일의 형식은 다음과 같다.

```text
A   0.2                         255,255,255
C   0,0,0       0,0,-1      70
L   0,0,0       1               255,255,255
pl  0,-10,0     0,1.0,0         255,255,225
sp  0,0,-4      1               255,0,0
cy  -1,0,-4     0,1,0   1   2   10,0,25
```

| 요소 | 인자 |
|---|---|
| `A` 주변광 | 밝기, 색 |
| `C` 카메라 | 위치, 방향(단위벡터), 화각 |
| `L` 광원 | 위치, 밝기, 색 |
| `pl` 평면 | 위치, 법선(단위벡터), 색 |
| `sp` 구 | 중심, 지름, 색 |
| `cy` 원기둥 | 위치, 축(단위벡터), 지름, 높이, 색 |
| `co` 원뿔 (bonus) | 위치, 축(단위벡터), 지름, 높이, 색 |

## 주요 기능

두 사람이 함께 만든 프로그램 전체의 기능이다. 누가 무엇을 맡았는지는 `팀 구성과 내 역할`에 적었다.

- 장면 파일 파싱: 요소 종류, 인자 개수, 실수 형식, 색 범위(0~255), 방향 벡터의 단위벡터 여부, `A`·`C`·`L`의 개수를 검사한다. 하나라도 어긋나면 `Error`를 출력하고 종료한다.
- 도형: 평면, 구, 원기둥, 원뿔(bonus)
- 조명: 주변광, 난반사, 정반사(bonus), 그림자, 여러 개의 색 광원(bonus)
- 표면: 체커보드와 범프맵(bonus). 도형 줄 끝에 맵 번호를 적으면 범프맵이, 생략하면 체커보드가 적용된다.
- 실행 중 조작: 카메라를 이동·회전하고, 오브젝트를 선택해 위치, 회전, 높이, 반지름을 바꾼다.
- 조명 성분 on/off: 원본 색, 주변광, 난반사, 정반사를 하나씩 끄고 켜며 성분별 결과를 볼 수 있다.
- 화면 분할 렌더링: 한 프레임에 모든 픽셀을 계산하지 않고 일정 간격의 픽셀만 갱신한다. 그래서 조작하는 동안에도 입력에 바로 반응한다.
- 오류 위치 출력: `DEBUG=1`로 빌드하면 오류가 난 함수, 파일, 줄 번호를 호출 경로대로 출력한다.

### 조작: 기본

| 입력 | 설명 |
|---|---|
| `ESC` | 프로그램 종료 |
| `F1` | 원본 색상(Original Color) on/off |
| `F2` | 주변광(Ambient Light) on/off |
| `F3` | 난반사광(Diffuse Light) on/off |
| `F4` | 정반사광(Specular Light) on/off |

### 조작: 카메라

| 입력 | 설명 |
|---|---|
| `w` | 앞으로 이동 |
| `a` | 왼쪽으로 이동 |
| `s` | 뒤로 이동 |
| `d` | 오른쪽으로 이동 |
| `Space` | 위로 이동 |
| `L Shift` | 아래로 이동 |
| 휠 버튼 드래그 | 카메라 회전 (Linux) |
| 우클릭 드래그 | 카메라 회전 (macOS) |

### 조작: 오브젝트

오브젝트를 좌클릭으로 선택한 다음 조절할 속성의 키를 누르고 마우스를 움직인다. 예를 들어 `p`와 `x`를 차례로 누르면 오브젝트가 마우스를 따라 x축 방향으로 이동한다.

| 입력 | 설명 |
|---|---|
| 좌클릭 | 오브젝트 선택 |
| `Enter` | 광원 선택 |
| `Tab` | 선택 취소 |
| `p` | 위치(Position) 조절 |
| `t` | 회전(Rotation) 조절 |
| `h` | 높이(Height) 조절 |
| `r` | 반지름(Radius) 조절 |
| `x` | x축 고정 |
| `y` | y축 고정 |
| `z` | z축 고정 |

## 기술 스택

- C
- MiniLibX: 창, 이미지, 입력 이벤트를 다룬다. Linux에서는 X11, macOS에서는 OpenGL과 AppKit 위에서 동작한다. 소스는 `external/`에 포함되어 있다.
- GNU Make
- 직접 작성한 라이브러리: `libft`(문자열, 리스트, `get_next_line`), `libvector`(3차원 벡터 연산), `libcustom`(`ft_error`, `ft_strtof`)

## 아키텍처

```text
external/   MiniLibX (Linux용, macOS용)
lib/        libft, libvector, libcustom
src/
  file/     .rt 파일을 읽어 요소 목록으로 변환
  Element/  요소별 구조체와 동작 (충돌 판정, 색 계산, 변형)
  draw/     매 프레임의 입력 처리, 광선별 색 계산, 화면 출력
  device/   MiniLibX 창과 키보드·마우스 상태
  bumpmap/  범프맵 텍스처 로드와 조회 (bonus)
data/       예시 장면, 파싱 오류 테스트 케이스, 범프맵 텍스처
tool/       파싱 오류 테스트 케이스를 차례로 실행하는 스크립트
```

디렉터리는 [The Pitchfork Layout](https://api.csswg.org/bikeshed/?force=1&url=https://raw.githubusercontent.com/vector-of-bool/pitchfork/develop/data/spec.bs)을 참고해 외부 코드(`external`), 재사용할 수 있는 라이브러리(`lib`), 이 프로그램의 코드(`src`)로 나눴다.

- 요소의 공통 구조: 카메라, 광원, 도형의 구조체는 모두 공통 구조체 `t_element`로 시작한다. `t_element`는 종류, 위치, 방향축, 색과 함께 함수 포인터 배열 `func[]`를 가진다. `Hit`, `HitColor`, `Update`, `Transform` 같은 동작은 이 배열의 인덱스로 찾아 호출한다. 그래서 렌더링과 조작 코드는 요소의 종류를 따지지 않고 `elem->func[Hit](...)`처럼 부르기만 하면 된다.
- 파일 형식과 계산의 분리: 0~255 정수 색(`t_rgb`)과 파싱용 임시 구조체는 `src/file` 안에서만 쓴다. 파싱이 끝나면 색은 0~1 범위의 실수 벡터로 바뀌므로, 나머지 코드는 파일 형식을 알 필요가 없다.
- 오류 전파: 실패한 함수는 `ft_error(__func__, __FILE__, __LINE__, errno)`를 반환한다. 그 함수를 호출한 쪽도 똑같이 반환하므로, 실패가 시작된 가장 안쪽 지점부터 `main`까지의 경로가 차례로 출력된다. 과제가 요구하는 `Error` 한 줄은 첫 호출에서만 출력하고, 위치 정보는 `DEBUG` 빌드에서만 출력한다.
- mandatory와 bonus의 분리: 과제 규칙에 따라 bonus 코드는 `_bonus` 파일에 따로 두어야 한다. `src/Makefile.mandatory`와 `src/Makefile.bonus`가 각각 소스 목록을 갖고 있어, 같은 이름의 함수를 구현한 파일만 바꿔 끼워 두 가지 실행 파일을 만든다.
- 플랫폼 분기: 키 코드와 마우스 좌표 조회처럼 Linux와 macOS에서 다른 부분은 `_linux.c`, `_macos.c` 파일로 나눴다. 어느 쪽을 컴파일할지는 Makefile이 `uname` 결과를 보고 고른다.

## 개발 과정

### 2024.08 개인 저장소로 이전
- 팀 저장소에서 작업한 이력을 개인 저장소로 옮겼다. 커밋 제목에 붙은 `(#숫자)`는 팀 저장소의 PR 번호다.
- 조작법을 정리한 README를 추가했다.

### 2023.07 ~ 2023.08 bonus 구현과 제출
- mandatory와 bonus의 빌드를 분리했다.
- 정반사를 구현하고, 여러 광원의 밝기를 합산하는 방식을 고쳤다.
- 체커보드, 범프맵, 원뿔이 추가되었다. (팀원)
- 스레드 8개로 화면을 나누어 그리는 렌더링(팀원 구현)을 병합했다가 제출 전에 되돌렸다. ([`7c9575f`](https://github.com/iijung/minirt/commit/7c9575f))
- `A`, `C`, `L`이 없는 장면 파일을 읽으면 비정상 종료하던 문제를 고쳤다.

같은 시기에 진행하던 42 과제 philosophers에서 멀티스레딩을 배웠고, 이를 miniRT의 렌더링에도 적용해 보기로 했다. 그런데 멀티스레드 구조로 바꾸자 속도가 오히려 느려졌다. 평가가 얼마 남지 않은 시점이어서 변경을 되돌리고 기존 방식으로 제출했다.

평가에서는 `DEBUG` 빌드의 오류 위치 출력, 실행 중 조작과 렌더링 속도, 디렉터리 구성이 언급되었다.

### 2023.07 MiniLibX 전환과 실시간 조작
- 그래픽 라이브러리를 MLX42에서 MiniLibX로 바꾸고 창과 이벤트 처리를 다시 작성했다. ([`2f71c83`](https://github.com/iijung/minirt/commit/2f71c83))
- Linux와 macOS에서 서로 다른 키 코드와 마우스 좌표 조회를 별도 파일로 분리했다.
- 선택한 오브젝트의 위치, 회전, 크기를 마우스로 바꾸는 조작을 구현했다.
- 프레임마다 화면의 일부 픽셀만 갱신하는 분할 렌더링이 추가되었다. (팀원)
- 자료형을 `float`에서 `double`로 바꿔, 그림자에 얼룩이 생기는 현상(shadow acne)과 빛이 새는 현상을 함께 해결했다. (팀원)

처음에 MLX42를 고른 것은 창 크기 조절 때문이었다. MiniLibX에서는 창 크기를 바꾸는 기능이 막혀 있었는데, 라이브러리 코드를 직접 고쳐 그 기능을 여는 것은 부정행위라고 판단했다. 그래서 그 기능이 열려 있는 MLX42를 썼다. 그런데 구현하는 도중에 MiniLibX를 써야 한다는 42서울의 공지가 나왔다. 공지에 따라 창 크기 조절 코드를 걷어 내고, 창과 이벤트 처리를 MiniLibX에 맞춰 다시 작성했다.

실시간 조작의 걸림돌은 렌더링 속도였다. 픽셀마다 광선을 계산하므로 프레임마다 화면 전체를 다시 그리면 입력을 따라가지 못한다. 그래서 화면을 작은 칸으로 나누고, 프레임마다 각 칸에서 픽셀 하나씩만 새로 계산하게 했다. 나머지 픽셀은 다음 프레임들에서 차례로 채워진다. 움직이는 동안에는 이전 화면이 잔상처럼 남지만 입력에는 바로 반응하고, 멈추면 곧 온전한 화면이 된다.

이 조작 기능은 디버깅에도 쓰였다. 장면 파일을 고쳐 다시 실행하지 않고도 카메라와 도형을 여러 방향으로 돌려 보며, 안티앨리어싱 같은 렌더링 결과가 제대로 나오는지 눈으로 확인할 수 있었다.

### 2023.07 mandatory 구현
- 평면, 구, 원기둥의 충돌 판정과 주변광, 난반사, 그림자가 구현되었다. (팀원)
- 파싱 코드를 `src/file`로 모으고, 요소 구조체들이 공통 구조체를 쓰도록 정리했다.
- 창 크기를 바꾸면 segmentation fault가 나던 문제를 고쳤다. 그리는 범위를 이미지가 아닌 창의 크기로 잡는 바람에 픽셀 배열 바깥에 쓰고 있었다. ([`c379e7d`](https://github.com/iijung/minirt/commit/c379e7d))
- 키보드로 카메라를 이동하고 마우스로 회전하는 조작을 구현했다.
- 방향 벡터가 단위벡터인지를 파싱 단계에서 검사하도록 했다.

### 2023.05 ~ 2023.06 빌드 환경과 파싱
- Makefile 구조를 잡고 그래픽 라이브러리와 `libft`를 연결했다.
- `.rt` 파일 파싱과 형식 검증을 구현하고, 오류 케이스마다 테스트용 장면 파일을 만들었다.
- 모든 요소 구조체가 공통 구조체로 시작하는 구조의 초안을 만들고, 요소의 종류로 함수를 찾아 호출하는 방식을 넣었다.
- 실패한 지점의 함수명, 파일, 줄 번호를 출력하는 `ft_error`를 만들었다.
- 창 띄우기와 3차원 벡터 라이브러리가 추가되었다. (팀원)

팀원의 Apple Silicon 맥북에서만 오류가 나고 다른 환경에서는 재현되지 않는 일이 있었다. 당시에는 칩 호환성과 관련된 오류가 잦았는데, 재현이 되지 않으니 어디서 실패하는지조차 알 수 없었다. 그래서 실패한 함수가 자신의 위치를 출력한 뒤 호출한 쪽으로 실패를 넘기도록 구조를 바꿨다. 오류가 난 환경에서 출력만 받아 오면, 그 환경이 없어도 원인 위치를 찾아 고칠 수 있게 하려는 것이었다.

실수를 어떤 형식까지 허용할지를 두고 팀원과 의견이 갈렸다. 과제 문서에 기준이 없어서 표준 함수 `strtof`와 같은 결과를 내도록 구현했는데, 그렇게 하면 `""`나 `"."`도 0으로 읽힌다. 그래서 `sp 0,0, 20 255,0,0`처럼 값이 빠진 줄도 오류 없이 통과했다. 팀원은 이 방식으로는 사용자의 실수를 걸러 내지 못한다고 지적했다. 논의 끝에 `숫자.숫자` 또는 `.숫자` 형식이 아니면 오류로 처리하도록 바꿨다.
