<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Thế Giới Nhỏ Của Tôi</title>

<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond…ily=DM+Sans:wght@300;400;500&family=Great+Vibes&display=swap" rel="stylesheet">

<style>
:root{
--dark:#10090d;
--rose:#c28b99;
--gold:#e3c99c;
--cream:#f8eee9;
--muted:#d1b9bd;
}

*{margin:0;padding:0;box-sizing:border-box;scroll-behavior:smooth}

body{
color:var(--cream);
font-family:'DM Sans',sans-serif;
background:
radial-gradient(ellipse at 15% 15%,#8430468c,transparent 42%),
radial-gradient(ellipse at 85% 30%,#bf7d8f3b,transparent 38%),
linear-gradient(135deg,#10090d,#29121d,#10090d);
background-attachment:fixed;
overflow-x:hidden;
}

.glow{
position:fixed;width:400px;height:400px;
border-radius:50%;filter:blur(100px);
opacity:.2;pointer-events:none;
animation:float 12s infinite alternate;
}
.one{background:#c04d70;top:10%;left:-180px}
.two{background:#e5c18c;bottom:5%;right:-180px}

@keyframes float{
to{transform:translate(80px,50px)}
}

.sparkles{position:fixed;inset:0;z-index:20;pointer-events:none}
.sparkle{
position:absolute;width:3px;height:3px;
border-radius:50%;background:#ffe9bd;
box-shadow:0 0 8px 2px #ffdcaa;
animation:twinkle 3s infinite;
}
@keyframes twinkle{
50%{opacity:1;transform:scale(1.5)}
}

header{
position:fixed;top:0;width:100%;z-index:30;
padding:15px 5%;display:flex;
justify-content:space-between;align-items:center;
background:#10090dcc;backdrop-filter:blur(15px);
border-bottom:1px solid #e3c99c33;
}

.logo,.script{
font-family:'Great Vibes',cursive;
color:var(--gold);
}
.logo{font-size:36px;white-space:nowrap}

nav{display:flex;gap:14px;flex-wrap:wrap}
nav a{
color:var(--cream);text-decoration:none;
font-size:20px;
}
nav a:hover{color:var(--gold)}

section{
position:relative;z-index:1;
padding:110px 9%;
}

.label{
color:var(--gold);font-size:20px;
letter-spacing:4px;margin-bottom:20px;
}

.title{
font:400 clamp(48px,6.5vw,80px) 'Cormorant Garamond',serif;
}
.title em{color:var(--rose)}

.line{
width:65px;height:1px;
background:var(--gold);margin:28px auto;
}

.center,.about,.dream,.facebook,.closing{text-align:center}

.description{
color:var(--muted);
font-size:27px;
line-height:2;
max-width:900px;
margin:auto;
}

.script{font-size:50px;margin-top:25px}

/* TRANG CHỦ */
.hero{
min-height:100vh;display:flex;
align-items:center;padding-top:130px;
overflow:hidden;
}

.hero-inner{
position:relative;width:100%;
min-height:650px;display:flex;
align-items:center;
}

.hero-text{width:55%;z-index:3}

.hero h1{
font:400 clamp(70px,10vw,125px)/.9 'Cormorant Garamond',serif;
}
.hero h1 span{
display:block;color:var(--rose);font-style:italic;
}

.hero-description{
max-width:550px;
color:var(--muted);
font-size:27px;
line-height:2;
margin-top:20px;
}

.hero-image{
position:absolute;right:-5%;top:50%;
transform:translateY(-50%);
width:65%;height:85vh;z-index:1;
}

.hero-image img{
width:100%;height:100%;
object-fit:cover;opacity:.85;
mask-image:linear-gradient(to right,transparent,black 45%);
}

/* GIỚI THIỆU */
.profile-info{
display:grid;grid-template-columns:repeat(2,1fr);
gap:20px;max-width:850px;margin:45px auto;
}

.profile-item,.club-card{
background:#ffffff0a;
border:1px solid #e3c99c44;
transition:.4s;
}

.profile-item{padding:25px}
.profile-item:hover,.club-card:hover{
transform:translateY(-5px);
border-color:var(--gold);
}

.profile-item span{
color:var(--gold);
font-size:19px;
letter-spacing:3px;
}

.profile-item h3{
font:500 38px 'Cormorant Garamond',serif;
margin-top:12px;
}

/* SỞ THÍCH */
.hobby-grid,.club-container{
display:grid;grid-template-columns:repeat(2,1fr);
gap:30px;margin-top:45px;
}

.hobby-card{
height:420px;position:relative;overflow:hidden;
}

.hobby-card img{
width:100%;height:100%;
object-fit:cover;opacity:.85;transition:.7s;
}

.hobby-card:hover img{transform:scale(1.06)}

.hobby-card:after{
content:"";position:absolute;inset:0;
background:linear-gradient(transparent 40%,#0f080cee);
}

.hobby-info{
position:absolute;bottom:30px;left:30px;z-index:2;
}

.hobby-name{font:48px 'Cormorant Garamond',serif}

.hobby-info p{
color:var(--muted);
margin-top:8px;
font-size:25px;
}

/* NGÔI TRƯỜNG MƠ ƯỚC */
.dream-image{
width:min(850px,100%);height:420px;
margin:40px auto 30px;overflow:hidden;
}

.dream-image img{
width:100%;height:100%;
object-fit:cover;transition:.7s;
}

.dream-image:hover img{transform:scale(1.04)}

/* VIDEO */
.video-section{
text-align:center;
background:linear-gradient(180deg,transparent,#782d2d20,transparent);
}

.video-box{
width:min(850px,100%);
aspect-ratio:16/9;margin:40px auto;
border:1px solid #e3c99c55;
box-shadow:0 0 45px #e3c99c29;
}

.video-box iframe{
width:100%;height:100%;border:0;
}

/* CÂU LẠC BỘ */
.clubs{
background:linear-gradient(180deg,transparent,#782d2d20,transparent);
}

.club-card{overflow:hidden}
.club-card.full{grid-column:1/-1}

.club-images{
display:grid;
grid-template-columns:1fr 1fr;
gap:5px;height:250px;
}

.club-images img{
width:100%;height:100%;
object-fit:cover;transition:.5s;
}

.club-card:hover img{transform:scale(1.04)}

.club-content{padding:25px}

.club-number{
color:var(--gold);
font-size:19px;
letter-spacing:3px;
}

.club-content h3{
font:500 45px 'Cormorant Garamond',serif;
color:var(--rose);margin:12px 0;
}

.club-content p{
color:var(--muted);
font-size:26px;
line-height:2;
}

/* FACEBOOK */
.fb-button{
display:inline-block;margin-top:28px;
padding:17px 42px;color:var(--gold);
border:1px solid var(--gold);
text-decoration:none;letter-spacing:2px;
font-size:22px;
}

.fb-button:hover{
background:var(--gold);color:var(--dark);
}

/* KẾT THÚC */
.closing{
padding:125px 20px;
background:radial-gradient(ellipse,#9137503d,transparent 70%);
}

.closing .script{font-size:65px}

footer{
text-align:center;padding:28px;
color:#a88d94;font-size:19px;
letter-spacing:2px;
border-top:1px solid #e3c99c22;
}

/* HIỆU ỨNG */
.reveal{
opacity:0;transform:translateY(30px);
transition:.9s;
}
.reveal.show{opacity:1;transform:none}

/* RESPONSIVE */
@media(max-width:800px){
header{flex-direction:column;gap:10px}
nav{justify-content:center;gap:10px}
nav a{font-size:17px}
section{padding:90px 7%}

.hero-inner{min-height:680px;align-items:flex-end}
.hero-text{width:100%;padding-bottom:50px}
.hero-image{
width:100%;height:75%;top:0;
right:0;transform:none;opacity:.6;
}
.hero-image img{
mask-image:linear-gradient(to bottom,black 25%,transparent);
}
.hero h1{font-size:80px}

.hobby-grid,.club-container{grid-template-columns:1fr}
.club-card.full{grid-column:auto}
.hobby-card{height:380px}
.dream-image{height:300px}
.club-images{height:220px}
}

/* ĐIỆN THOẠI */
@media(max-width:500px){
.profile-info{grid-template-columns:1fr}
.title{font-size:49px}
.script{font-size:40px}
.hero h1{font-size:68px}

nav a{font-size:15px}

.label{font-size:17px}

.description,.hero-description{
font-size:22px;
line-height:1.9;
}

.profile-item span{font-size:17px}
.profile-item h3{font-size:32px}

.hobby-info p{font-size:21px}

.club-number{font-size:16px}
.club-content h3{font-size:36px}

.club-content p{
font-size:22px;
line-height:1.9;
}

.fb-button{font-size:19px}
footer{font-size:16px}
}
</style>
</head>

<body>

<div class="glow one"></div>
<div class="glow two"></div>
<div class="sparkles" id="sparkles"></div>

<header>
<div class="logo">Thế Giới Nhỏ</div>
<nav>
<a href="#home">Trang chủ</a>
<a href="#about">Giới thiệu</a>
<a href="#hobbies">Sở thích</a>
<a href="#dream">Ước mơ</a>
<a href="#video">Video</a>
<a href="#clubs">Câu lạc bộ</a>
<a href="#facebook">Facebook</a>
</nav>
</header>

<!-- TRANG CHỦ -->
<section class="hero" id="home">
<div class="hero-inner">

<div class="hero-text">
<div class="label">CHÀO MỪNG ĐẾN VỚI THẾ GIỚI CỦA TÔI</div>
<h1>Thế Giới<span>Riêng Tôi</span></h1>
<div class="script">Một chút về tôi</div>
<div class="line"></div>
<p class="hero-description">
Xin chào! Đây là góc nhỏ lưu giữ những sở thích, ước mơ
và những điều đặc biệt tạo nên câu chuyện của riêng mình.
</p>
</div>

<div class="hero-image">
<img src="QA.jpg" alt="Ảnh cá nhân">
</div>

</div>
</section>

<!-- GIỚI THIỆU -->
<section class="about reveal" id="about">
<div class="label">01 — GIỚI THIỆU</div>
<h2 class="title">Đôi nét về <em>bản thân</em></h2>
<div class="line"></div>

<p class="description">
Mình là một người yêu thích khám phá những điều mới mẻ,
trân trọng những khoảnh khắc giản dị và luôn nuôi dưỡng
trong mình những ước mơ đẹp.
</p>

<div class="profile-info">
<div class="profile-item">
<span>HỌ VÀ TÊN</span>
<h3>Trần Thị Quỳnh Anh</h3>
</div>

<div class="profile-item">
<span>LỚP</span>
<h3>12A4</h3>
</div>
<div class="profile-item">
<span>NGÀY SINH</span>
<h3>29/09/2009</h3>
</div>

<div class="profile-item">
<span>CUNG HOÀNG ĐẠO</span>
<h3>Thiên Bình ♎</h3>
</div>
</div>

<div class="script">Mỗi ngày là một câu chuyện mới</div>
</section>

<!-- SỞ THÍCH -->
<section class="reveal" id="hobbies">
<div class="center">
<div class="label">02 — SỞ THÍCH</div>
<h2 class="title">Những điều <em>mình yêu thích</em></h2>
<div class="line"></div>
<p class="description">
Những niềm vui nhỏ khiến mỗi ngày trở nên thú vị hơn.
</p>
</div>

<div class="hobby-grid">

<div class="hobby-card">
<img src="https://i.imgur.com/C9J8M4e.jpeg" alt="Nghe nhạc">
<div class="hobby-info">
<div class="hobby-name">Nghe nhạc ♫</div>
<p>Giai điệu cho những cảm xúc</p>
</div>
</div>

<div class="hobby-card">
<img src="https://i.imgur.com/Nly5c8t.jpeg" alt="Chơi game">
<div class="hobby-info">
<div class="hobby-name">Chơi game</div>
<p>Thế giới của niềm vui và khám phá</p>
</div>
</div>

</div>
</section>

<!-- NGÔI TRƯỜNG MƠ ƯỚC -->
<section class="dream reveal" id="dream">
<div class="label">03 — ƯỚC MƠ</div>
<h2 class="title">Ngôi trường <em>mơ ước</em></h2>
<div class="line"></div>

<div class="dream-image">
<img src="https://i.imgur.com/foHW43j.jpeg" alt="Ngôi trường mơ ước">
</div>

<p class="description">
Đây là ngôi trường mình luôn mong muốn được theo học.
Mình hy vọng một ngày nào đó sẽ được đặt chân đến nơi đây,
học tập, trưởng thành và tạo nên thật nhiều kỷ niệm đẹp.
</p>
</section>

<!-- VIDEO VỀ NGÔI TRƯỜNG -->
<section class="video-section reveal" id="video">
<div class="label">04 — KHÁM PHÁ ƯỚC MƠ</div>
<h2 class="title">Video về <em>ngôi trường mơ ước</em></h2>
<div class="line"></div>

<p class="description">
Cùng khám phá không gian, vẻ đẹp và những điều thú vị
tại ngôi trường mà mình luôn mong muốn được theo học.
</p>

<div class="video-box">
<iframe width="560" height="315" src="https://www.youtube.com/embed/XYJ7M8QVD2w?si=PKO67YfHKnFE1zDo" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>
</section>

<!-- CÂU LẠC BỘ -->
<section class="clubs reveal" id="clubs">
<div class="center">
<div class="label">05 — HOẠT ĐỘNG HỌC ĐƯỜNG</div>
<h2 class="title">Câu lạc bộ <em>của trường</em></h2>
<div class="line"></div>

<p class="description">
Mỗi câu lạc bộ là một màu sắc riêng, nơi học sinh được
khám phá năng lực, theo đuổi đam mê và viết nên những
dấu ấn đáng nhớ dưới mái trường Hòn Gai.
</p>
</div>

<div class="club-container">

<!-- HÒN GAI 360 -->
<div class="club-card">
<div class="club-images">
<img src="1.jpg" alt="Hòn Gai 360 1">
<img src="2.jpg" alt="Hòn Gai 360 2">
</div>

<div class="club-content">
<div class="club-number">01 — TRUYỀN THÔNG & SỰ KIỆN</div>
<h3>Hòn Gai 360</h3>
<p>
Là nơi lưu giữ và lan tỏa những khoảnh khắc đáng nhớ
của tuổi học trò. Với góc nhìn sáng tạo cùng những
khung hình đầy cảm xúc, Hòn Gai 360 đưa các hoạt động,
sự kiện và câu chuyện học đường đến gần hơn với mọi người.
</p>
</div>
</div>

<!-- HG RADIO -->
<div class="club-card">
<div class="club-images">
<img src= "3.jpg" alt="HG Radio 1">
<img src= "4.jpg" alt="HG Radio 2">
</div>

<div class="club-content">
<div class="club-number">02 — PHÁT THANH & SÁNG TẠO</div>
<h3>CLB Phát thanh / HG Radio</h3>
<p>
Không cần xuất hiện trước ánh đèn sân khấu, HG Radio
vẫn có thể chạm đến người nghe bằng sức mạnh của
giọng nói và cảm xúc. Mỗi chương trình là một câu chuyện,
một thông điệp ý nghĩa, góp phần tạo nên những thanh âm
thân thuộc của mái trường.
</p>
</div>
</div>

<!-- Hòn Gai Basketball Club  -->
<div class="club-card">
<div class="club-images">
<img src="5.jpg" alt=" Basketball 1">
<img src="6.jpg" alt="Basketball 2">
</div>

<div class="club-content">
<div class="club-number">03 — THỂ THAO</div>
<h3>Hòn Gai Basketball Club</h3>
<p>
Không chỉ là nơi dành cho những bạn yêu thích bóng rổ, đây còn là môi trường để rèn luyện tinh thần đồng đội, sự kiên trì và bản lĩnh. Mỗi trận đấu, mỗi buổi tập đều mang đến cơ hội học hỏi, kết nối và cùng nhau chinh phục những thử thách mới.
</p>
</div>
</div>

<!-- ĐỘI TNXK -->
<div class="club-card">
<div class="club-images">
<img src= "7.jpg" alt="TNXK 1">
<img src= "8.jpg" alt="TNXK 2">
</div>

<div class="club-content">
<div class="club-number">04 — TÌNH NGUYỆN & TRÁCH NHIỆM</div>
<h3>Đội Thanh niên xung kích (TNXK)</h3>
<p>
Mang trong mình tinh thần nhiệt huyết và trách nhiệm,
Đội TNXK luôn sẵn sàng góp sức trong các hoạt động
của nhà trường. Từ giữ gìn nề nếp đến hỗ trợ sự kiện
và phong trào Đoàn, mỗi hành động nhỏ đều góp phần
xây dựng một môi trường học đường văn minh, năng động.
</p>
</div>
</div>

<!-- Hon Gai Art Club-->
<div class="club-card full">
<div class="club-images">
<img src="9.jpg" alt="Art Club 1">
<img src="10.jpg" alt="Art Club 2">
</div>

<div class="club-content">
<div class="club-number">05 — ÂM NHẠC & KẾT NỐI</div>
<h3>Hòn Gai Art Club</h3>
<p>
Là nơi hội tụ những bạn trẻ có niềm đam mê với nghệ thuật biểu diễn, đặc biệt là nhảy múa và các hoạt động văn nghệ. Đây là môi trường để các thành viên thể hiện tài năng, sự sáng tạo, tự tin tỏa sáng trên sân khấu và cùng nhau tạo nên những màn trình diễn đầy màu sắc.
</p>
</div>
</div>

</div>
</section>

<!-- FACEBOOK -->
<section class="facebook reveal" id="facebook">
<div class="label">06 — GÓC NHỎ CỦA TÔI</div>
<h2 class="title">Trang <em>Facebook</em></h2>
<div class="line"></div>

<p class="description">
Nơi lưu giữ những khoảnh khắc và chia sẻ một chút
về cuộc sống thường ngày.
</p>

<a class="fb-button"
href="https://www.facebook.com/profile.php?id=61593357511161"
target="_blank"
rel="noopener noreferrer">
GHÉ THĂM FACEBOOK
</a>
</section>

<!-- LỜI KẾT -->
<section class="closing reveal">
<div class="script">Cảm ơn bạn đã ghé thăm</div>
<h2 class="title">Thế giới nhỏ <em>của tôi</em></h2>
<div class="line"></div>

<p class="description">
Mong rằng bạn đã tìm thấy một chút điều thú vị
trong thế giới nhỏ bé này.
</p>
</section>

<footer>
MỘT GÓC NHỎ · MỘT CÂU CHUYỆN RIÊNG
</footer>

<script>
const area=document.getElementById("sparkles");

for(let i=0;i<85;i++){
let s=document.createElement("span");
s.className="sparkle";
s.style.left=Math.random()*100+"%";
s.style.top=Math.random()*100+"%";
s.style.animationDelay=Math.random()*5+"s";
s.style.animationDuration=2+Math.random()*4+"s";
area.appendChild(s);
}

const observer=new IntersectionObserver(entries=>{
entries.forEach(e=>{
if(e.isIntersecting)e.target.classList.add("show");
});
},{threshold:.12});

document.querySelectorAll(".reveal").forEach(el=>{
observer.observe(el);
});
</script>

</body>
</html>
