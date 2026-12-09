# 조율명함_김홍석

디지털 명함 템플릿(snu-card 기반)입니다. 개인 연락처와 소속 정보는 모두 `[대괄호]` 자리표시자나 `your-email@example.com`, `+820000000000` 같은 예시 값으로 바꿔 두었습니다.

## 채울 곳

1. **index.html**
   - `DATA.ko`, `DATA.en`의 `[이름]`, `[직함]`, `[소속]`, `[주소]`, `[기관명]` 등
   - 이메일과 전화번호: `your-email@example.com`, `+820000000000`를 실제 값으로 바꿉니다 (링크와 vCard 모두 같은 값 사용)
   - 상단 `<meta>` 태그의 `[이름]`, `[직함]`, `[소속]`, `[기관명]`
   - `og:url`, `og:image`의 `YOUR-DOMAIN`은 배포 후 실제 주소로 바꿉니다
2. **contact-ko.vcf**, **contact-en.vcf**: 자리표시자와 이메일, 전화번호를 채웁니다
3. **make_qr.py**: `CONTACT_VCARD`의 이름, 기관, 전화, 이메일을 같은 값으로 맞춥니다
4. **manifest.webmanifest**: `name`, `short_name`의 `[이름]`을 채웁니다
5. **snu-logo.png**: 서울대 마크가 들어 있습니다. 다른 기관이면 이 파일을 교체하고, 아이콘 세 개(`icon-192.png`, `icon-512.png`, `apple-touch-icon.png`)와 index.html 안의 base64 로고도 새로 만들어야 합니다

## 배포 후

```powershell
python make_qr_page.py https://<배포주소>/
python make_qr.py contact
```

- `make_qr_page.py`는 `qr-page.png`, `qr-page.svg`, `qr-page-logo.png`를 만듭니다
- `make_qr.py contact`는 `qr-contact.png`를 만듭니다
- 두 스크립트를 실행하기 전에 Python 3.12와 `pip install qrcode pillow`가 필요합니다
