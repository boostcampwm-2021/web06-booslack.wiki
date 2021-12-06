# ⚙ Setting

## ⚙ 기술 스택

* Frontend

![React](https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB)
![TypeScript](https://img.shields.io/badge/typescript-%23007ACC.svg?style=for-the-badge&logo=typescript&logoColor=white)
![Recoil](https://img.shields.io/badge/recoil-%23593d88.svg?style=for-the-badge&logoColor=white)

* Backend

![Express.js](https://img.shields.io/badge/express.js-%23404d59.svg?style=for-the-badge&logo=express&logoColor=%2361DAFB)
![TypeScript](https://img.shields.io/badge/typescript-%23007ACC.svg?style=for-the-badge&logo=typescript&logoColor=white)
![Jest](https://img.shields.io/badge/-jest-%23C21325?style=for-the-badge&logo=jest&logoColor=white)
![typeorm](https://img.shields.io/badge/typeorm-F54A2A?style=for-the-badge&logoColor=white)

* Devops

![NCLOUD](https://img.shields.io/badge/NCLOUD-5C2D91?style=for-the-badge&logoColor=white)
![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/githubactions-%232671E5.svg?style=for-the-badge&logo=githubactions&logoColor=white)

* `es6` 로 통일한다.
* `프론트엔드` 파트는 `FP 프로그래밍` 을 지향한다.
* `프론트엔트` 파트는 atomic design pattern을 적용한다.

## ⚙ 디자인

`booslack` 디자인 링크 : [Go to Link](https://www.figma.com/file/LitV4Pk6GKCvlZ79LK9gYK/web06-UI-%2F-UX?node-id=0%3A1)

## ⚙ C4 Diagram

`booslack` C4 Diagram
링크 : [Go to Link](https://www.figma.com/file/LitV4Pk6GKCvlZ79LK9gYK/web06-UI-%2F-UX?node-id=37%3A2)

## ⚙ 백로그

`booslack` 백로그
링크 : [Go to Link](https://docs.google.com/spreadsheets/d/1zkaadTCgS84wkg1UKc_VOk76dwwiniVcjUOhy0LHzlo/edit#gid=0)

* 매주 금요일에 milestone을 진행하면서 다음 주 구현 할당량을 설정합니다.
* 매주 월요일 데일리스크럼 이후 `due-date`, `time` 을 설정하고 매주 금요일 회고시간에 `feature 우선순위` 를 설정합니다.

## ⚙ Datebase ERD

> 2021-11-10 기준 ERD입니다.

![erd-version3](https://user-images.githubusercontent.com/42922298/144778608-786ca585-6ae4-4979-9e15-447dac3bd156.png)

## ⚙ API 명세

> 2021-11-10 API 명세서입니다.

### 🔗 User 파트 API

| METHOD  | 기능  | URL  | 비고 |
|---|---|---|---|
| `get`  |  `getAllUsers` | `/api/users`  |   |
| `get`  |  `getOneUser` | `/api/users/:id`  |   |
| `post`  |  `addOneUser` | `/api/users`  |   |
| `put`  |  `updateOneUser` | `/api/users/:id`  |   |
| `delete`  |  `deleteOneUser` | `/api/users/:id`  |   |

### 🔗 Login 파트 API

| METHOD  | 기능  | URL  | 비고 |
|---|---|---|---|
| `get`  |  `redirectToFrontend` | `/api/login`  |   |
| `get`  |  `githubCallback` | `/api/login/github/callback`  |   |
| `post`  |  `postUserInfo` | `/api/login/info`  |   |
| `get`  |  `getUserLogout` | `/api/login/logout`  |   |
| `post`  |  `postUserSignUp` | `/api/login/signup`  |   |
| `post`  |  `postChangePassword` | `/api/login/changepassword`  |   |
| `post`  |  `postUserLogin` | `/api/login/login`  |   |

### 🔗 Workspace 파트 API

| METHOD  | 기능  | URL  | 비고 |
|---|---|---|---|
| `get`  |  `getAllWorkspaces` | `/api/workspaces`  |   |
| `get`  |  `getOneWorkspace` | `/api/workspaces/:id`  |   |
| `post`  |  `addOneWorkspace` | `/api/workspaces`  |   |
| `put`  |  `updateOneWorkspace` | `/api/workspaces/:id`  |   |
| `delete`  |  `deleteOneWorkspace` | `/api/workspaces/:id`  |   |

### 🔗 Channel 파트 API

| METHOD  | 기능  | URL  | 비고 |
|---|---|---|---|
| `post`  | `addUserToChannel`  | `/api/channels/userToChannel`  |   |
| `delete`  |  `deleteUserFromChannel` | `/api/channels/userFromChannel`  |   |
| `get`  |  `getChannelsThatUserIn` | `/api/channels/channelsThatUserIn`  |   |
| `get`  |  `getAllChannels` | `/api/channels`  |   |
| `get`  |  `getOneChannel` | `/api/channels/:id`  |   |
| `post`  |  `addOneChannel` | `/api/channels`  |   |
| `put`  |  `updateOneChannel` | `/api/channels/:id`  |   |
| `delete`  |  `deleteOneChannel` | `/api/channels/:id`  |   |

## ⚙ 폴더 구조

> 2021-11-10 기준 폴더 구조입니다.

### 🔗 백엔드 파트 폴더 구조

![image](https://user-images.githubusercontent.com/42922298/140981351-a31e0776-4e8f-4e26-ac3f-781e5895dd40.png)

### 🏃‍♀ 프론트엔드 파트 폴더 구조

![20211110_032137](https://user-images.githubusercontent.com/42922298/140982529-a5bacdb3-a59b-41b0-9122-65486c3bbef6.png)
