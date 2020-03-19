#### DB 크롤링 기준
 - 리스트: 주간 인기 리스트(pt=wk)만. (실시간 인기 리스트/NEW X) 
 - 지역: '전국'은 제외. 

#### 지역
 - 테이블명: areacode 
   컬럼: a_area(지역코드), r_areacode(지역1depth), r_areadetail(지역2depth) 
 - 지역 1depth 14개, 지역 2depth 148개 
 - 지역 1depth는 행정구역상의 '시' 단위가 아니다.
   지역 1depth 예시) 서울강남, 서울강북, ... 

#### 테마
 - 메인 테마 50개, 상세 테마 276개 
 - 상세테마의 수가 너무 많아, DB 정제 필요(잘 안 쓰이는 테마 제거) 
 - 관련 테이블: mainThema(메인테마), detailThema(상세테마), infoThema(가게가 가지고 있는 테마) 

#### r_No  
 - 몇 번째 지역의 몇 번째 페이지의 몇 번째 글인지를 체크해서, 음식점 번호가 겹치지 않게 하였음. 
 - r_No = z + j * category + i * page * category     
   0<=i<ac.size(), 0<=j<page, 0<=z<category 해서 for문 돌림  
   (ac.size(): 지역 코드 개수 / page: 총 페이지 / category: 리스트 한 페이지당 게시물 총 갯수 (list size. 25개.))
   