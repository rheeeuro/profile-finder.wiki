## Keywords
<kbd><img src="https://user-images.githubusercontent.com/47638660/117340504-ed76f880-aedb-11eb-881d-d1fff0253c19.png" width="700px"></kbd>
* We conducted [surveys](https://docs.google.com/forms/d/e/1FAIpQLSeEF4SXPWPC7goQfV_8lrEZ0jxA0qAEMhjPEtGrFMBEouuC8A/viewform) through various video production companies and [video-related communities](https://www.filmmakers.co.kr/board/8598152), and selected five keywords for each male and female.
* Female keywords: 귀여운, 섹시한, 우아한, 청순한, 풋풋한
* Male keywords: 귀여운, 시크한, 섹시한, 시크한, 터프한

## Webpage Structure
<kbd><img src="https://user-images.githubusercontent.com/47638660/115106684-3143a580-9fa1-11eb-810b-71e0cf00e006.png" width="700px"></kbd>
### Global
- HOME: /
- JOIN: /join
- LOGIN: /login
- LOGOUT: /logout
- SEARCH: /search
### Users
- USERS: /users
- USER_DETAIL: /:id
- EDIT_PROFILE: /edit-profile
- CHANGE_PASSWORD: /change-password
- ME: /me
### Recruits
- RECRUITS: /recruits
- UPLOAD_RECRUIT: /upload-recruit
- RECRUIT_DETAIL: /:id
- EDIT_RECRUIT: /:id/edit
- DELETE_RECRUIT: /:id/delete
- APPLY: /:id/apply
- LIST: /:id/list
### Resumes
- RESUMES: /resumes
- UPLOAD_RESUME: /upload-resume
- RESUME_DETAIL: /:id
- EDIT_RESUME: /:id/edit
- DELETE_RESUME: /:id/delete
### Github
- GITHUB: /auth/github
- GITHUB_CALLBACK: /auth/github/callback
### Naver
- NAVER: /auth/naver
- NAVER_CALLBACK: /auth/naver/callback
### API
- API: /api
- REGISTER_VIEW: /:id/view

## Backend Pattern
<kbd><img src="https://user-images.githubusercontent.com/47638660/117342840-a0485600-aede-11eb-9afc-0d4d963cf475.png" width="700px"></kbd>
* [MVC Pattern](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller)

## Database structure
### User
- name: String
- email: String
- naverId: Number
- githubId: Number
- avatarUrl: String
- resumes: [ObjectId(Resume)]
- recruitList: [ObjectId(Recruit)]
- applyList: [ObjectId(Recruit)]

### Recruit
- title: String
- gender: String
- part: String
- description: String
- views: Number
- creator: ObjectId(User)
- createdAt: Date
- deadline: Date
- resumeList: [ObjectId(Resume)]

### Resume
- imgUrlOne: String
- imgUrlTwo: String
- imgUrlThree: String,
- gender: String
- birth: Number
- name: String
- description: String,
- createdAt: Date
- creator: ObjectId(User)
- keywordA: Number
- keywordB: Number
- keywordC: Number
- keywordD: Number
- keywordE: Number