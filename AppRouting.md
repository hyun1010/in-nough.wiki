# Next.js 라우팅

Next.js는 파일 기반 라우팅을 사용하여 URL과 페이지 파일의 경로를 매핑합니다. 이 문서에서는 그룹 라우팅(Group Routing)과 인터셉터 라우팅(Interceptor Routing)에 대해 다루겠습니다.

## 1. 그룹 라우팅 (Group Routing)

그룹 라우팅은 여러 개의 관련된 라우트를 하나의 그룹으로 묶어 관리하는 방식입니다. Next.js에서는 파일 시스템을 기반으로 라우팅을 정의하기 때문에, 관련된 페이지들을 하나의 폴더로 묶어서 라우팅할 수 있습니다.

### 폴더 기반 라우팅

Next.js에서는 폴더와 파일의 구조에 따라 자동으로 URL을 결정합니다. 예를 들어, `pages/blog/index.js`는 `/blog` 경로로, `pages/blog/[id].js`는 `/blog/:id`와 같은 동적 라우팅을 처리합니다.

### 라우팅의 그룹화

관련된 라우트를 하나의 폴더에 배치하여 관리할 수 있습니다. 예를 들어, `/admin`과 관련된 페이지들을 `pages/admin` 폴더에 배치하면, `/admin`과 그 하위 경로들(`/admin/settings`, `/admin/users`)을 그룹화하여 관리할 수 있습니다.

```bash
pages/
  ├── blog/
  │   ├── index.js  # /blog
  │   └── [id].js   # /blog/:id
  └── admin/
      ├── index.js  # /admin
      └── settings.js # /admin/settings
