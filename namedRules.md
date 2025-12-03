# 專案開發程式架構定義與命名原則

# 專案架構介紹

## 原由

目前資訊部從挑工系統開始導入前後端分離的程式架構以符合現代程式開發，並且開發的系統使用容器化進行佈署。 對於未來的專案也將採用此架構進行開發，為未來專案維護與開發，故建立此文件進行參照。

## 專案架構

- 專案採用前端與後端分離進行開發，前端使用Next.js 搭配TypeScript 進行開發;後端則採用ASP.NET Core for C#進行開發。
- 專案架構完成後，會進行導入Docker 與 Docker-Compose 進行佈署。
- 資料庫使用容器化的MySQL 8.0 以上版本。

# 前端程式架構與說明

## 前端程式架構

- 主要參照Next.js 官方網站教學文件並搭配套件本身性質進行程式架構分類。
- 前端專案命名，以小寫英文字命名。如需加上前綴則以-分離。 例: text-app
- 新建專案則以當時最新版本的範本進行配置。如Next.js 14.x 的配置
    
    ```shell
    What is your project named? » text-app                                  (輸入專案名稱)
    Would you like to use TypeScript? » No / Yes                            (選擇 Yes)
    Would you like to use ESLint? » No / Yes                                (選擇 Yes)
    Would you like to use Tailwind CSS? » No / Yes                          (選擇 No)
    Would you like to use `src/` directory? » No / Yes                      (選擇 Yes)
    Would you like to use App Router? (recommended) » No / Yes              (選擇 Yes)
    Would you like to customize the default import alias (@/*)? » No / Yes  (選擇 No)  
    
    
    ```
    
    完成配，將會進行設定與安裝相關套件
    
    ```shell
      Using npm.
    
      Initializing project with template: app
    
      Installing dependencies:
      - react
      - react-dom
      - next
    
     Installing devDependencies:
     - typescript
     - @types/node
     - @types/react
     - @types/react-dom
     - eslint
     - eslint-config-next
    
    
    ```
    
    完成新建專案設定與配置。

### 程式檔案結構

- 以下為挑工系統優化-旅宿挑工的前端程式結構。

```text
./industry (專案名稱)
├─public (靜態資源)
├─src (原始碼)
│   ├─app (頁面)
│   │   ├─login
│   │   │   ├─layoute.tsx
│   │   │   └─page.tsx
│   │   ├─layout.tsx (Root 排版)
│   │   └─page.tsx (Root 頁面)
│   ├─components (自訂元件)
│   │   └─Header.tsx.tsx (Header 元件)
│   │   └─Sidebar.tsx (Sidebar 元件)
│   │   └─SidebarItem.tsx (Sidebar內 menu item 元件)
│   │   └─Regiatry.tsx (styled-component 註冊元件)
│   ├─atoms (Jotai 狀態管理)
│   │   └─userAtom.ts (使用者Atom)
│   ├─contexts (本文狀態管理)
│   │   └─userContext.ts (使用者本文)
│   │	├─contexts (初始值定義)
│   │   │    └─userContext.ts (使用者初始值定義)
│   ├─hooks (Hooks狀態管理)
│   │   ├─useFetch.tsx (提取API資料Hooks)
│   │   └─useLogin.tsx (登入提取API資料Hooks)
│   ├─types (資料類型定義)
│   │   └─loginType.ts (登入型態定義)
│   │   └─userType.ts (使用者資料型態定義)
│   ├─styles  (CSS樣式)
│   │	└─globals.ts
│   ├─utils (實用工具)
│   │	├─common.ts (通用資料轉換)
│   │	└─fetcher.ts (提取資料)
├─.env.development
├─.env.production
└─next.config.mjs

```

### 專案配置檔設定

- next.config.mjs

```typescript
import type { NextConfig } from 'next'
const nextConfig: NextConfig = {
    reactStrictMode: true,
    /* config options here */
   reactCompiler: true,  // next.js 16 新增
    // 環境變數
    env: {
      SECRET: process.env.SECRET,
      MODE: process.env.MODE,
      API_URL: process.env.API_URL,    
    },
    compiler: {
      styledComponents: true,
    },
   allowedDevOrigins: ["http://localhost:3000"],
};

export default nextConfig;

```

- tsconfig.json

```json
{
  "compilerOptions": {
    "lib": [
      "dom",
      "dom.iterable",
      "esnext"
    ],
    "allowJs": true,
    "skipLibCheck": true,
    "strict": true,
    "noEmit": true,
    "esModuleInterop": true,
    "module": "esnext",
    "moduleResolution": "bundler",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "jsx": "preserve",
    "incremental": true,
    "plugins": [
      {
        "name": "next"
      }
    ],
    "paths": {
      "@/*": [
        "./src/*"
      ]
    },
    "target": "ES2017"
  },
  "include": [
    "next-env.d.ts",
    "**/*.ts",
    "**/*.tsx",
    ".next/types/**/*.ts"
  ],
  "exclude": [
    "node_modules"
  ]
}

```

### 專案套件管理設定檔

- 範例為Next.js 16 建立的專案設定黨，預設React 版本為 19.2
- package.json

```json
{
  "name": "專案名稱",
  "version": "0.1.0",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "eslint"
  },
  "dependencies": {
    "react": "19.2.0",
    "react-dom": "19.2.0",
    "next": "16.0.0"
  },
  "devDependencies": {
    "babel-plugin-react-compiler": "1.0.0",
    "typescript": "^5",
    "@types/node": "^20",
    "@types/react": "^19",
    "@types/react-dom": "^19",
    "eslint": "^9",
    "eslint-config-next": "16.0.0"
  }
}


```

# 後端程式架構與說明

- 所有專案的後端程式框架採用 ASP.NET Core 作為標準開發。
- 使用語言為 C#
- 佈署模式使用 Docker 搭配 Docker-compose 進行。

### 建立專案

### 程式結構

- 以下為挑工系統優化-旅宿挑工的前端程式結構。

```text
./InsdusyBackend (專案名稱)
  ├─Utils (實用程式)
  │  ├─common.cs
  │  ├─FileUploadPath.cs
  │  ├─Mail.cs
  │  ├─SQLHelper.cs 
  │	 └─TokenCrypto.cs (JWT 加密)
  ├─ExceptionMiddleware (中介層)
  │  └─ExceptionMiddleware.cs
  │  └─ExceptionMiddlewareExtensions.cs
  ├─Admin (管理者後台)
  │	  ├─Endpoints (端點) 
  │   │    ├─UsersGroup.cs  
  │   │    ├─RolesGroup.cs
  │   │    └─CommonGroup.cs
  │	  ├─Authorization (認證與驗證)
  │   │    ├─AdminAuthActionFilter.cs
  │   │    ├─AdminToken.cs
  │   │    └─AdminTokenManager.cs
  ├─Member (挑工前台)
  │   ├─Endpoints (端點)
  │   │    ├─SalesGroup.cs
  │   │    ├─LaborGroup.cs
  │   │    └─CommonGroup.cs
  │	  ├─Authorization (認證與驗證)
  │   │    ├─MemberAuthActionFilter.cs
  │   │    ├─MemberToken.cs
  │   │    └─MemberTokenManager.cs
  ├─FileUpload (上傳檔案存放區)
  ├─Models (資料型態模型)
  │	├─ApiResult.cs (API返回資料型態)
  │	├─FamilyType.cs (挑工家庭成員)
  │	└─PostFileType.cs (上傳檔案資料型態)
  ├─InsdusyBackend.csproj (專案檔)
  ├─InsdusyBackend.sln (Visual Studio 方案檔)
  ├─appsettings.Development.json
  ├─appsettings.json (應用配置設定檔)
  ├─docker-compose.yml (容器佈署檔)
  ├─Dockerfile (容器設定檔)
  └─Program.cs (程式進入點)

```

- 端點(Endpoint)底下路由群組(RouteGroup)的類別與定義RouteGroupBuilder命名範例，預設採用: 路由群組(.NET core 8 新增):
- MscrmBackend.Admin.Endpoints : 命名空間
- UserLoginGroup : 路由群組，對應檔案名稱 =&gt; UserLoginGroup.cs
- MapUserLoginApi : 以功能項命名的API路由群組

```text
-- 端點目錄下的檔案名稱: UserLoginGroup.cs => API的功能項名稱後面加 Group，表示使用路由群組(RouteGroup)。
                       UserLoginEndpoint.cs =>  API的功能項名稱後面加 Endpoint，表示使用端點路由(EndpointRoute)。
                       
namespace MscrmBackend.Admin.Endpoints
{
    -- 路由群組
    public static class UserLoginGroup
    {
        public static RouteGroupBuilder MapUserLoginApi(this RouteGroupBuilder group)
        {
          ...
        }
    }
    
    -- 端點路由
    public static void UserLoginEndpoints(this IEndpointRouteBuilder routes)
    {
        ...
    }
}

```