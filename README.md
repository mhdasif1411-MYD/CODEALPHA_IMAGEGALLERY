# CODEALPHA_IMAGEGALLERY
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Responsive Image Gallery</title>
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">
<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:'Poppins',sans-serif;
}

html{
    scroll-behavior:smooth;
}

body{
    background:#050505;
    color:#ffffff;
    min-height:100vh;
    overflow-x:hidden;
    background:#000;
}

header{
    text-align:center;
    padding:45px 20px 25px;
}

header h1{
    font-size:3.4rem;
    font-weight:700;
    letter-spacing:4px;
    text-transform:uppercase;
    background:linear-gradient(to right,#ffffff,#7c7c7c);
    -webkit-background-clip:text;
    -webkit-text-fill-color:transparent;
    margin-bottom:12px;
}

header p{
    color:#bdbdbd;
    font-size:1rem;
}

.filter-buttons{
    display:flex;
    justify-content:center;
    flex-wrap:wrap;
    gap:14px;
    margin:25px auto 45px;
    padding:0 20px;
}

.filter-btn{
    padding:10px 24px;
    border:1px solid rgba(255,255,255,0.12);
    border-radius:40px;
    background:#111111;
    color:#d1d5db;
    cursor:pointer;
    transition:0.4s ease;
    font-size:0.95rem;
    background:rgba(255,255,255,0.08);
}

.filter-btn:hover,
.filter-btn.active{
    background:white;
    color:black;
    transform:translateY(-4px);
    box-shadow:0 12px 30px rgba(255,255,255,0.15);
}

.gallery{
    width:94%;
    max-width:1450px;
    margin:auto;
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(260px,1fr));
    gap:24px;
    padding-bottom:60px;
}

.gallery-item{
    position:relative;
    overflow:hidden;
    border-radius:22px;
    cursor:pointer;
    transition:0.45s ease;
    background:#111111;
    border:1px solid rgba(255,255,255,0.08);
    box-shadow:0 10px 25px rgba(0,0,0,0.4);
}

.gallery-item:hover{
    transform:translateY(-8px);
    box-shadow:0 10px 20px rgba(255,255,255,0.05);
}

.gallery-item img{
    width:100%;
    height:320px;
    object-fit:cover;
    display:block;
    transition:0.6s ease;
    filter:none;
}

.gallery-item:hover img{
    transform:scale(1.12);
    filter:brightness(45%);
}

.gallery-item .overlay{
    position:absolute;
    inset:0;
    display:flex;
    justify-content:flex-end;
    align-items:flex-start;
    flex-direction:column;
    padding:24px;
    opacity:0;
    transition:0.5s ease;
    background:rgba(0,0,0,0.6);
}

.gallery-item:hover .overlay{
    opacity:1;
}

.overlay h3{
    font-size:1.4rem;
    margin-bottom:6px;
    transform:translateY(20px);
    transition:0.4s ease;
}

.overlay span{
    color:#d1d5db;
    font-size:0.92rem;
    letter-spacing:1px;
    transform:translateY(20px);
    transition:0.5s ease;
}

.gallery-item:hover .overlay h3,
.gallery-item:hover .overlay span{
    transform:translateY(0);
}

.lightbox{
    position:fixed;
    top:0;
    left:0;
    width:100%;
    height:100%;
    background:rgba(0,0,0,0.96);
    display:none;
    justify-content:center;
    align-items:center;
    z-index:999;
    padding:20px;
    background:rgba(0,0,0,0.95);
}

.lightbox.active{
    display:flex;
}

.lightbox-content{
    position:relative;
    width:90%;
    max-width:950px;
}

.lightbox img{
    width:100%;
    border-radius:18px;
    animation:zoom 0.45s ease;
    border:1px solid rgba(255,255,255,0.12);
}

@keyframes zoom{
    from{
        transform:scale(0.75);
        opacity:0;
    }
    to{
        transform:scale(1);
        opacity:1;
    }
}

.close-btn{
    position:absolute;
    top:-55px;
    right:0;
    font-size:2.3rem;
    color:white;
    cursor:pointer;
    transition:0.3s ease;
}

.close-btn:hover{
    transform:rotate(90deg);
}

.nav-btn{
    position:absolute;
    top:50%;
    transform:translateY(-50%);
    background:rgba(255,255,255,0.08);
    color:white;
    border:none;
    width:58px;
    height:58px;
    border-radius:50%;
    font-size:1.5rem;
    cursor:pointer;
    transition:0.35s ease;
    backdrop-filter:blur(10px);
}

.nav-btn:hover{
    background:white;
    color:black;
    transform:translateY(-50%) scale(1.08);
}

.prev{
    left:-80px;
}

.next{
    right:-80px;
}

.image-title{
    text-align:center;
    margin-top:18px;
    font-size:1.15rem;
    color:#f5f5f5;
    letter-spacing:1px;
}

footer{
    text-align:center;
    padding:25px;
    color:#6b7280;
    font-size:0.9rem;
    letter-spacing:1px;
}

@media(max-width:900px){
    .prev{
        left:12px;
    }

    .next{
        right:12px;
    }

    .nav-btn{
        width:48px;
        height:48px;
    }
}

@media(max-width:600px){
    header h1{
        font-size:2.3rem;
        letter-spacing:2px;
    }

    .gallery-item img{
        height:240px;
    }

    .filter-btn{
        padding:8px 18px;
        font-size:0.85rem;
    }

    .overlay h3{
        font-size:1.1rem;
    }
}
</style>
</head>
<body>

<header>
    <h1>IMAGE GALLERY</h1>
    <p>Responsive Gallery with Lightbox, Hover Effects, Navigation & Filters</p>
</header>

<div class="filter-buttons">
    <button class="filter-btn active" data-filter="all">All</button>
    <button class="filter-btn" data-filter="nature">Nature</button>
    <button class="filter-btn" data-filter="city">City</button>
    <button class="filter-btn" data-filter="animals">Animals</button>
    <button class="filter-btn" data-filter="travel">Travel</button>
    <button class="filter-btn" data-filter="technology">Technology</button>
</div>

<div class="gallery">

    <div class="gallery-item" data-category="nature">
        <img src="https://picsum.photos/id/1018/600/400" alt="Nature 1">
        <div class="overlay">
            <h3>Mountain View</h3>
            <span>Nature</span>
        </div>
    </div>

    <div class="gallery-item" data-category="city">
        <img src="https://picsum.photos/id/1011/600/400" alt="City 1">
        <div class="overlay">
            <h3>Modern City</h3>
            <span>City</span>
        </div>
    </div>

    <div class="gallery-item" data-category="animals">
        <img src="https://picsum.photos/id/1025/600/400" alt="Animal 1">
        <div class="overlay">
            <h3>Beautiful Dog</h3>
            <span>Animals</span>
        </div>
    </div>

    <div class="gallery-item" data-category="nature">
        <img src="https://picsum.photos/id/1039/600/400" alt="Nature 2">
        <div class="overlay">
            <h3>Green Forest</h3>
            <span>Nature</span>
        </div>
    </div>

    <div class="gallery-item" data-category="city">
        <img src="https://picsum.photos/id/1043/600/400" alt="City 2">
        <div class="overlay">
            <h3>Urban Lights</h3>
            <span>City</span>
        </div>
    </div>

    <div class="gallery-item" data-category="animals">
        <img src="https://picsum.photos/id/1062/600/400" alt="Animal 2">
        <div class="overlay">
            <h3>Wild Bird</h3>
            <span>Animals</span>
        </div>
    </div>

    <div class="gallery-item" data-category="travel">
        <img src="https://picsum.photos/id/1040/600/400" alt="Travel 1">
        <div class="overlay">
            <h3>Travel Diaries</h3>
            <span>Travel</span>
        </div>
    </div>

    <div class="gallery-item" data-category="technology">
        <img src="https://picsum.photos/id/180/600/400" alt="Technology 1">
        <div class="overlay">
            <h3>Future Technology</h3>
            <span>Technology</span>
        </div>
    </div>

</div>

<!-- LIGHTBOX -->
<div class="lightbox" id="lightbox">
    <div class="lightbox-content">
        <span class="close-btn" id="closeBtn">&times;</span>
        <button class="nav-btn prev" id="prevBtn">❮</button>
        <img id="lightboxImg" src="" alt="">
        <button class="nav-btn next" id="nextBtn">❯</button>
        <div class="image-title" id="imageTitle"></div>
    </div>
</div>

<script>
const galleryItems = document.querySelectorAll('.gallery-item');
const lightbox = document.getElementById('lightbox');
const lightboxImg = document.getElementById('lightboxImg');
const imageTitle = document.getElementById('imageTitle');
const closeBtn = document.getElementById('closeBtn');
const prevBtn = document.getElementById('prevBtn');
const nextBtn = document.getElementById('nextBtn');
const filterButtons = document.querySelectorAll('.filter-btn');

let currentIndex = 0;
let visibleItems = [...galleryItems];

function showImage(index){
    const img = visibleItems[index].querySelector('img');
    const title = visibleItems[index].querySelector('h3').innerText;

    lightboxImg.src = img.src;
    imageTitle.innerText = title;
}

galleryItems.forEach((item,index)=>{
    item.addEventListener('click',()=>{
        visibleItems = [...document.querySelectorAll('.gallery-item')]
        .filter(el => el.style.display !== 'none');

        currentIndex = visibleItems.indexOf(item);
        lightbox.classList.add('active');
        showImage(currentIndex);
    });
});

closeBtn.addEventListener('click',()=>{
    lightbox.classList.remove('active');
});

nextBtn.addEventListener('click',()=>{
    currentIndex = (currentIndex + 1) % visibleItems.length;
    showImage(currentIndex);
});

prevBtn.addEventListener('click',()=>{
    currentIndex = (currentIndex - 1 + visibleItems.length) % visibleItems.length;
    showImage(currentIndex);
});

window.addEventListener('click',(e)=>{
    if(e.target === lightbox){
        lightbox.classList.remove('active');
    }
});

// Keyboard Navigation
window.addEventListener('keydown',(e)=>{
    if(!lightbox.classList.contains('active')) return;

    if(e.key === 'ArrowRight'){
        currentIndex = (currentIndex + 1) % visibleItems.length;
        showImage(currentIndex);
    }

    if(e.key === 'ArrowLeft'){
        currentIndex = (currentIndex - 1 + visibleItems.length) % visibleItems.length;
        showImage(currentIndex);
    }

    if(e.key === 'Escape'){
        lightbox.classList.remove('active');
    }
});

// FILTER SYSTEM
filterButtons.forEach(button=>{
    button.addEventListener('click',()=>{

        document.querySelector('.filter-btn.active').classList.remove('active');
        button.classList.add('active');

        const filter = button.getAttribute('data-filter');

        galleryItems.forEach(item=>{
            if(filter === 'all' || item.getAttribute('data-category') === filter){
                item.style.display = 'block';
            }
            else{
                item.style.display = 'none';
            }
        });
    });
});
</script>

<footer>
    Simple Responsive Image Gallery Project
</footer>

</body>
</html>
