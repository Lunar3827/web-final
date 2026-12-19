# 사이트 이름
<!-- TODO README: 맨 위 제목(사이트 이름), 아래 목록과 표를 내 사이트에 맞게 채우기 -->
- 한 줄 소개 : 친구와 함께 감상할 영화를 소개하는 사이트
- 만든 사람 : 배찬희(Lunar3827)
- 사이트 주소 : https://Lunar3827.github.io/web-final/
- 저장소 주소 : https://github.com/Lunar3827/web-final
- Velog 글 : https://velog.io/@harry1111/...
- 키 관리 : 키는 keys.js에 적어 저장소에 함께 올립니다(공개). 브라우저가 부르는 키는 어떻게 해도 배포 사이트에서 보이므로 무료 교육용 키만 씁니다.

## 페이지
| 페이지 | 파일 | 보여 주는 것 |
|---|---|---|
| 보드 | index.html, board.js, board.css | 현재 상영중인 영화 20편 |
| 박스오피스 | boxoffice.html, boxoffice.js, boxoffice.css | 전날 기준 박스오피스 10위 |
| 상세 | detail.html, detail.js, detail.css | 각 영화의 개봉일, 장르, 상영시간, 줄거리 |
| 플러스원 | pages/Lunar3827/ | 독서의 즐거움 웹사이트 |

## 사용 API
| API | 제공기관 | 대표 요청 주소(키 자리는 KEY) | 키 이름 | 쓰는 페이지 |
|---|---|---|---|---|
| TMDB | TiVo | https://api.themoviedb.org/3/search/movie?api_key=e03e1f2cb4e752e050f9f9e1ac8c6380&language=ko-KR&query= | TMDB_KEY | 보드, 상세, 박스오피스(포스터) |
| KOBIS | 영화진흥위원회 | http://www.kobis.or.kr/kobisopenapi/webservice/rest/boxoffice/searchDailyBoxOfficeList.json?key=88134c6040f0772dc43a19d468c44634&targetDt=20261202 | KOBIS_KEY | 박스오피스 |
| Goodle Books | Google | https://www.googleapis.com/books/v1/volumes?q=%22%22&key=AIzaSyDHf13fXJVq1r_pLq_TAIonZx6xvIaY_sg | GOOGLE_BOOKS_KEY | 플러스원 |

## 기능 확인표
| 기능 | 상태(완성, 일부, 없음) | 시연 방법 |
|---|---|---|
| 1 TMDB 실시간 목록 | 완성 | |
| 2 요청을 바꾸는 검색 | 완성 | |
| 3 정렬 2가지 | 완성 | |
| 4 상세 두 번째 호출(목록에 없던 정보 2개) | 완성 | |
| 5 찜과 찜 모두 지우기 | 일부 | |
| 6 KOBIS 박스오피스 + TMDB 영화 포스터 매칭 | 완성 | |
| 플러스원 페이지(키가 필요한 API) | 완성 | |
| 도전 과제(했다면 이름) | | |

## 주고받은 페이지
보낸 PR(아웃바운드: 내 플러스원을 받아 간 사람)

| 받아 간 사람 아이디 | PR 링크 |
|---|---|
| tnals0522 | https://github.com/tnals0522/web-final/tree/main/pages |
| nazign | https://github.com/nazign/web-final/tree/main/pages |
| binbin-ai | https://github.com/binbin-ai/web-final/tree/main/pages |
| bowmouse | https://github.com/bowmouse/web-final/tree/main/pages |
| nope1015 | https://github.com/nope1015/web-final/tree/main/pages |

받은 PR(인바운드: 내 사이트 메뉴에 단 동료 페이지)

| 보낸 사람 아이디 | 페이지 이름 | PR 링크 |
|---|---|---|
| tnals0522 | MUPIKC | https://github.com/tnals0522/web-final/tree/main/pages |
| nazign | 날씨네(Nal-cine) | https://github.com/nazign/web-final/tree/main/pages |
| binbin-ai | 개봉일에 어떤 사건이? | https://github.com/binbin-ai/web-final/tree/main/pages |
| bowmouse | 무비 앤 북 | https://github.com/bowmouse/web-final/tree/main/pages |
| nope1015 | HOVIE | https://github.com/nope1015/web-final/tree/main/pages |

## 첫 사용자 의견과 고친 것
- 받은 의견 3줄 : 없음
- 고친 것 1개 : 없음

## 생성형 AI 사용 내역 (없으면 "없음")
- 날짜, 질문 요지, 답변 요약, 채택 여부, 관련 파일 :
