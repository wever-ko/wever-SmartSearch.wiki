Welcome to the wever-SmartSearch wiki!

[Google](https://github.com/wever-ko/wever-SmartSearch/wiki/Google-검색-연산자)  
[Youtube](https://github.com/wever-ko/wever-SmartSearch/wiki/Youtube-검색-연산자)  
[Naver](https://github.com/wever-ko/wever-SmartSearch/wiki/Naver-검색-연산자)
## 공통
| UI 키워드 | Code 키워드 | 기능 | 데이터 타입 |
| :-----: | :-----: | :-----: | :-----: |
| 정확 | exact | 정확히 일치하는 단어 | Array<String> |
| 포함 | include | 결과에서 포함 | Array<String> |
| 제외 | exclude | 결과에서 제외 | Array<String> |
| 또는 | or | 결과에 하나 이상 포함 | Array<String> |

## Naver
* 공통에 전부포함

## Google
| UI 키워드 | Code 키워드 | 기능 | 데이터 타입 |
| :-----: | :-----: | :-----: | :-----: |
| 사이트 | site | 특정 사이트 내에서 검색 | String |
| 파일 | type | 특정 형식의 파일만 검색 <br> (.pdf, .ps, .dwf, .kml, .kmz, .xls, .ppt, .doc, .rtf, .swf)| Array<String> |

## Youtube
| UI 키워드 | Code 키워드 | 기능 | 데이터 타입 |
| :-----: | :-----: | :-----: | :-----: |
| 채널 | channel | 채널만 검색 | Array<String> |
| 영화 | movie | 영화만 검색 | Array<String> |
| 재생목록 | playlist | 재생목록만 검색 | Array<String> |
| 제목 | intitle | 제목에서만 검색 | Array<String> |
| 기간 | time | 특정 기간 내 (1시간, 하루, 일주일, 한달, 1년) 검색 | String |