
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>NAVER</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;
 background:#fff;
 color:#222;
 font-family:Arial,"Malgun Gothic",sans-serif;
}
header{
 height:52px;
 display:flex;
 justify-content:space-between;
 align-items:center;
 padding:0 18px;
 color:#555;
 font-size:14px;
}
.logo{
 text-align:center;
 color:#03c75a;
 font-size:42px;
 font-weight:900;
 letter-spacing:-3px;
 margin:28px 0 25px;
}
.search{
 height:54px;
 margin:0 16px;
 border:2px solid #03c75a;
 border-radius:8px;
 display:flex;
 align-items:center;
 padding:0 15px;
}
.search input{
 flex:1;
 min-width:0;
 border:0;
 outline:0;
 font-size:16px;
}
.search button{
 background:none;
 border:0;
 color:#03c75a;
 font-size:23px;
}
.services{
 display:grid;
 grid-template-columns:repeat(5,1fr);
 text-align:center;
 padding:25px 8px;
 gap:24px 0;
}
.service{
 font-size:12px;
 color:#333;
}
.service span{
 display:block;
 font-size:23px;
 margin-bottom:9px;
 color:#333;
}
.ad{
 margin:0 15px 18px;
 height:100px;
 background:#f7f8fa;
 display:flex;
 align-items:center;
 justify-content:center;
 color:#aaa;
 font-size:12px;
}
.tabs{
 display:flex;
 overflow-x:auto;
 white-space:nowrap;
 gap:22px;
 padding:16px;
 border-top:1px solid #eee;
 border-bottom:1px solid #eee;
 font-size:14px;
}
.tabs .active{color:#03c75a;font-weight:bold}
.section{
 padding:18px 16px;
 border-bottom:8px solid #f5f6f8;
}
.section h3{
 font-size:17px;
 margin:0 0 12px;
}
.news{
 padding:14px 0;
 border-bottom:1px solid #eee;
 font-size:14px;
 line-height:1.5;
}
.news:last-child{border:0}
.result{
 display:none;
 padding:20px 16px;
}
.balls{
 display:flex;
 gap:9px;
 flex-wrap:wrap;
 margin:22px 0;
}
.ball{
 width:42px;
 height:42px;
 border-radius:50%;
 background:#fbc400;
 color:white;
 display:flex;
 justify-content:center;
 align-items:center;
 font-weight:bold;
 font-size:17px;
}
footer{
 padding:30px;
 text-align:center;
 color:#999;
 font-size:12px;
}
</style>
</head>
<body>

<header>
 <span>메뉴</span>
 <span>알림　MY</span>
</header>

<div class="logo">NAVER</div>

<form class="search" id="searchForm">
 <input id="query" placeholder="검색어를 입력하세요">
 <button type="submit">⌕</button>
</form>

<div class="services">
 <div class="service"><span>✉</span>메일</div>
 <div class="service"><span>▤</span>카페</div>
 <div class="service"><span>✎</span>블로그</div>
 <div class="service"><span>▣</span>쇼핑</div>
 <div class="service"><span>▥</span>뉴스</div>
 <div class="service"><span>⌖</span>지도</div>
 <div class="service"><span>▧</span>웹툰</div>
 <div class="service"><span>▷</span>TV</div>
 <div class="service"><span>☼</span>날씨</div>
 <div class="service"><span>＋</span>더보기</div>
</div>

<div class="ad">광고</div>

<div class="tabs">
 <span class="active">추천</span>
 <span>뉴스</span>
 <span>엔터</span>
 <span>스포츠</span>
 <span>경제</span>
 <span>쇼핑</span>
 <span>라이프</span>
</div>

<div id="home">
 <section class="section">
  <h3>뉴스</h3>
  <div class="news">오늘의 주요 뉴스</div>
  <div class="news">사회 · 경제 · 세계 소식</div>
  <div class="news">최신 뉴스 확인하기</div>
 </section>
 <section class="section">
  <h3>쇼핑</h3>
  <div class="news">인기 상품 및 쇼핑 정보</div>
  <div class="news">오늘의 추천 상품</div>
 </section>
</div>

<div class="result" id="lotto">
 <h3>로또 검색 결과</h3>
 <p>검색 결과</p>
 <div class="balls">
  <div class="ball">4</div>
  <div class="ball">5</div>
  <div class="ball">6</div>
  <div class="ball">18</div>
  <div class="ball">24</div>
  <div class="ball">34</div>
 </div>
</div>

<footer>
 NAVER 스타일 개인 제작 페이지
</footer>

<script>
document.getElementById("searchForm").addEventListener("submit",function(e){
 e.preventDefault();
 const q=document.getElementById("query").value.trim();

 if(q.includes("로또")){
  document.getElementById("home").style.display="none";
  document.getElementById("lotto").style.display="block";
 }else if(q){
  location.href="https://search.naver.com/search.naver?query="+encodeURIComponent(q);
 }
});
</script>

</body>
</html>
