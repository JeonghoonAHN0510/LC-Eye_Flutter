-----

# ⚛️ LC-Eye Flutter – LCI 조회 앱 플랫폼

> **LC-Eye 플랫폼의 사용자 경험(UX)을 담당하는 Flutter 기반 App**  <br>
> 🔗 프로젝트Notion [바로가기](https://lceye.notion.site/LC-Eye-2a2094d4983480369aa4fe1a6163688f) <br>
> 🔗 단일 서버용 GitHub [GitHub 바로가기](https://github.com/JeonghoonAHN0510/LC-Eye) <br>
> 🔗 다중 서버용 GitHub [Back_Member](https://github.com/JeonghoonAHN0510/LC-Eye_Member) &nbsp;|&nbsp; [Back_Project](https://github.com/JeonghoonAHN0510/LC-Eye_Project) &nbsp;|&nbsp; [React](https://github.com/JeonghoonAHN0510/LC-Eye_React) &nbsp;|&nbsp; [Flutter](https://github.com/JeonghoonAHN0510/LC-Eye_Flutter) <br>
> 📃 발표자료 [PDF 바로가기](https://drive.google.com/file/d/139mwUQxmyiBQZLN5WCTaBkCL4sBBORIk/view?usp=sharing) <br>
> 💻 시연영상 [영상 바로보기](https://drive.google.com/file/d/1objnc56YuQeHpYGFZkyLe-8hU9B_7Fpt/view)

-----

## 🧭 프로젝트 개요

**LC-Eye**는 제품·공정 단위의 투입물·산출물 데이터를 기반으로 환경부하를 정량화하는 툴입니다.
서비스의 확장성과 유지보수성을 높이기 위해 \*\*Member Server(회원/인증)\*\*와 \*\*Project Server(계산/관리)\*\*로 백엔드를 분리하였으며, **Redis Pub/Sub**를 통해 서버 간 데이터 정합성을 유지합니다.

프론트엔드는 **Flutter**로 구축하여 App 기반의 조회 기능만을 담당하고 있습니다.

  - **개발기간:** 2025.11.05 \~ 2025.11.27 (3주)
  - **팀명:** LC-Eye
  - **인원:** 3명
    - 옹태경 - **팀장** / LCI 계산 로직 / S3 파일 처리 / Front 총괄 / 발표
    - 민성호 - **JSON 추천 로직** / 투입물·산출물·process 로직 / Flutter 총괄
    - 안정훈 - **MSA 기반 서버 분리** / 서버 간 통신 / Redisson 분산 락 / 버전 관리 / Front 공통 레이아웃

-----

## ⚙️ 개발환경

| 분류 | 기술 스택 |
|------|-------------|
| **Framework** | **Flutter** |
| **Language** | **Dart** |
| **Network** | Dio |


-----

## 🧱 아키텍처 개요

### 🗂 디렉토리 구조

```bash
lib/
└── LC-Eye/
    ├── config/
    │   └── api_config.dart              # API 기본 설정 및 Dio 인스턴스 관리
    ├── pages/
    │   ├── MainPage.dart                # 메인 페이지
    │   ├── ProjectInfoPage.dart         # 프로젝트 상세 정보 페이지 (탭/아코디언 구조)
    │   ├── ProjectListPage.dart         # 프로젝트 목록 조회 페이지
    │   ├── ProjectExchangeWidget.dart   # 투입물/산출물 데이터 테이블 위젯
    │   ├── ProjectBasicInfoWidget.dart  # 기본 정보 표시 위젯
    │   └── ProjectResultWidget.dart     # LCI 결과 표시 위젯
    └── main.dart                        # 앱 진입점 (Entry Point) 및 라우팅 설정
```

-----

> "**Redux Toolkit**을 활용한 상태 관리의 효율성을 체감할 수 있었으며, \*\*사용자 중심의 UI(Split View)\*\*를 직접 구현하며 프론트엔드 아키텍처 설계 역량을 키울 수 있었습니다."
>
> **- LC-Eye 개발팀**
