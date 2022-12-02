# 홈페이지
- `GET /`
- 리액트 홈페이지 제공

# 장르 조회 api
- `GET /api/genre?mbti=<mbti>`

## 요청 파라미터
- mbti: 장르를 조회할 mbti

## 반환 타입
``` json
{
  "genre": "String"
}
```

# 영화 목록 조회 api
- `GET /api/movie_list?mbti=<mbti>`

## 요청 파라미터
- mbti: 영화 목록을 조회할 mbti

## 반환 타입
``` json
{
  "movies": "Movie[]"
}
```

**Movie**
``` json
{
  "title": "String",
  "link": "String",
  "image_link": "String",
  "director": "String",
  "pubYear": "String",
  "userRating": "Float"
}
```


# 설명 조회 api
- `GET /api/description?mbti=<mbti>`

## 요청 파라미터
- mbti: 설명을 조회할 mbti

## 반환 타입
``` json
{
  "description": "String"
}
```