# 조율명함_김홍석

Collective Joy Consulting 디지털 명함 (김홍석 / Scott Kim). 한국어·English 전환, 연락처(.vcf) 저장 기능이 있는 단일 페이지입니다.

- 페이지: https://morabian7-ux.github.io/collective-joy-card/
- QR: `qr-page-logo.png` (가운데 조율 로고 포함), `qr-page.png`, `qr-page.svg`

## 개인 연락처 추가 (선택)

공개 페이지에는 이메일·휴대폰을 넣지 않았습니다. 추가하려면:

1. **index.html**의 `var EMAIL = "";`, `var TEL = "";`에 값을 넣습니다. 값이 있으면 해당 줄이 자동으로 나타납니다.
2. **contact-ko.vcf**, **contact-en.vcf**에 `TEL;TYPE=CELL:+82...`, `EMAIL;TYPE=WORK:...` 줄을 추가합니다.

## 문구·디자인 수정

- **index.html** `DATA.ko`, `DATA.en`: 이름, 직함, 주소, 기관명
- 색상은 `:root`의 `--navy`, `--navy-soft`를 바꾸면 됩니다 (로고 블루 #1d5fb5 기준)
- **cj-logo.png** (전체 로고), **cj-mark.png** (마크만): 로고 파일이며 명함 하단과 QR 가운데에 사용됩니다
- 아이콘 `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`는 cj-mark.png로 만들어져 있습니다

## QR 다시 만들기

페이지 주소가 바뀌면 (Python 3.12, `pip install qrcode pillow` 필요):

```powershell
python make_qr_page.py https://morabian7-ux.github.io/collective-joy-card/
```
