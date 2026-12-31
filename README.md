# Motion Artboard: call for artists

`index.html` 한 파일에 글과 디자인이 들어 있고, 사진은 `images`, 글꼴은 `fonts` 폴더에 있습니다. 빌드 과정과 스크립트는 없습니다.

## VS Code에서 GitHub Pages로 올리기

1. VS Code에서 **File > Open Folder**로 이 `motion-artboard` 폴더를 엽니다.
2. 왼쪽 **Source Control** 아이콘을 누르고 **Publish to GitHub**를 고릅니다. 로그인 창이 뜨면 로그인합니다.
3. 저장소 이름은 `motion-artboard` 그대로 두고 **public repository**를 고릅니다.
4. GitHub 저장소 페이지의 **Settings > Pages**에서 Source를 **Deploy from a branch**, Branch를 **main**, 폴더를 **/ (root)**로 고르고 저장합니다.
5. 잠시 후 `https://sululalah.github.io/motion-artboard/`에서 열립니다.

## 나중에 수정하기

파일을 고쳐 저장한 뒤 **Source Control**에서 메시지를 쓰고 **Commit**, **Sync Changes**를 차례로 누르면 사이트도 바뀝니다.
내 컴퓨터에서 미리 보려면 `index.html`을 브라우저로 열거나, VS Code가 추천하는 Live Server 확장을 씁니다.

## 사진 추가하기

`images` 폴더에 사진을 넣고, `<div class="photos">` 안의 `<img>` 한 줄을 복사해 파일 이름을 바꿉니다.
`class="full"`이 있으면 전체 폭, 없으면 두 장이 나란히 놓입니다.

글꼴 Fraunces와 Arimo의 라이선스는 `fonts` 폴더에 있습니다.
