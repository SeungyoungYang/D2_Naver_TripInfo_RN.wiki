# Server 

## 1. Server

### 1-1 Platform
* Nginx
* Nodejs, Express

### 1-2 Server Architecture
![구조 설명](https://github.com/IMHOSUNG/D2_Naver_TripInfo_RN/blob/master/Example/ServerArchitecture.JPG)

## 2. DataBase

### 2-1 Platform
* MongoDB 

## 3. API information

### 3-1 Get
* /get/user/all	:   db에 있는 모든 user 정보
* /get/trip/all	:   db에 있는 모든 trip 정보
* /get/marker/all:   db에 있는 모든 marker 정보
* /get/img/all	:   db에 있는 모든 img 정보
* /get/user/:userId	:   user 중에 user id 정보가 일치하는 정보
* /get/user/friendList/:userId	:   user id를 통해 friend list를 받아옴
* /get/trip/:tripId		:   trip 중에 trip id 정보가 일치하는 정보
* /get/trip/user/:userId	:   trip 중에 user id 정보가 일치하는 정보
* /get/marker/:tripId	:   day 중에 trip id 정보가 일치하는 정보
* /get/img/:imgId		:   img id 를 통해 img를 실제 부를 때 사용

### 3-2 Post
* /post/user	:   user 정보 저장
* /post/trip		:   trip 정보 저장
* /post/marker	:   marker 정보 저장
* /post/img		:   img 정보 저장

### 3-3 Update
* /update/user/friendList/:userId		:   user의 friend list update
* /update/trip/:tripId			:   trip update
* /update/marker/:markerId			:   marker update
* /update/img/:imgId			:   img update

### 3-4 Delete
* /delete/user/:userId			:   유저 정보 삭제
* /delete/user/friendList/:userId		:   유저의 friend list 정보 삭제
* /delete/trip/:tripId			:   trip 정보 삭제
* /delete/marker/:markerId		:   marker 정보 삭제
* /delete/img/:imgId			:   img 정보 삭제
