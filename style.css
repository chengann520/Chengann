// 分店資料
const branches = [
    {
        name: "大安店 - 台北市",
        address: "台北市大安區仁愛路三段26號",
        phone: "0906-828-969",
        hours: "週一至週五：09:00-18:00",
        weekend: "週末：接受電話諮詢",
        ltcLink: "https://dosw.gov.taipei/News_Content.aspx?n=6854E6E5034F6BCD&sms=5020D35947A0ED8D&s=ADBB7FB587D24023",
        disabilityLink: "https://dosw.gov.taipei/News_Content.aspx?n=4D051AF0E1FF3B72&sms=BE9D598A6E448581&s=FF1D7920BA57FDB2",
        govLink: "https://dosw.gov.taipei/News_Content.aspx?n=6854E6E5034F6BCD&sms=5020D35947A0ED8D&s=ADBB7FB587D24023"
    },
    {
        name: "萬華店 - 台北市",
        address: "台北市萬華區漢口街2段56號",
        phone: "0906-828-969",
        hours: "週一至週五：09:00-18:00",
        weekend: "週末：接受電話諮詢",
        ltcLink: "https://dosw.gov.taipei/News_Content.aspx?n=6854E6E5034F6BCD&sms=5020D35947A0ED8D&s=9CDEB92224793490",
        disabilityLink: "https://dosw.gov.taipei/News_Content.aspx?n=4D051AF0E1FF3B72&sms=BE9D598A6E448581&s=D36F2EB36E77A1BB",
        govLink: "https://dosw.gov.taipei/News_Content.aspx?n=6854E6E5034F6BCD&sms=5020D35947A0ED8D&s=9CDEB92224793490"
    },
    {
        name: "三重總店 - 新北市",
        address: "新北市三重區成功路41巷29號",
        phone: "0906-828-969",
        hours: "週一至週五：09:00-18:00",
        weekend: "週末：接受電話諮詢",
        ltcLink: "https://dosw.gov.taipei/News_Content.aspx?n=6854E6E5034F6BCD&sms=5020D35947A0ED8D&s=469758A371F77065",
        govLink: "https://dosw.gov.taipei/News_Content.aspx?n=6854E6E5034F6BCD&sms=5020D35947A0ED8D&s=469758A371F77065"
    },
    {
        name: "板橋店 - 新北市",
        address: "新北市板橋區三民路2段23號",
        phone: "0906-828-969",
        hours: "週一至週五：09:00-18:00",
        weekend: "週末：接受電話諮詢",
        govLink: "https://newrepat.sfaa.gov.tw/home/pavs/vendor/detail/4bc1e2b4925683da0192935af3984d82"
    },
    {
        name: "中和店 - 新北市",
        address: "新北市中和區中原二街28號",
        phone: "0906-828-969",
        hours: "週一至週五：09:00-18:00",
        weekend: "週末：接受電話諮詢",
        govLink: "https://newrepat.sfaa.gov.tw/home/pavs/vendor/detail/4bc1e2b4925683da01928f0f674a69a8"
    },
    {
        name: "新店店 - 新北市",
        address: "新北市新店區安興路127之3號",
        phone: "0906-828-969",
        hours: "週一至週五：09:00-18:00",
        weekend: "週末：接受電話諮詢",
        govLink: "https://newrepat.sfaa.gov.tw/home/pavs/vendor/detail/4bc1e2b4925683da01928f1ddb8b6c52"
    },
    {
        name: "新莊店 - 新北市",
        address: "新北市新莊區富貴路492號",
        phone: "0906-828-969",
        hours: "週一至週五：09:00-18:00",
        weekend: "週末：接受電話諮詢",
        govLink: "https://newrepat.sfaa.gov.tw/home/pavs/vendor/detail/4bc1e2b4932907af0196618fef720cb2"
    }
];

// 分店資訊篩選（優先直接控制靜態 HTML 分店卡片顯示／隱藏，兼顧無 JS 爬蟲與即時篩選）
function renderBranches(region = 'all') {
    const container = document.getElementById('branches-container');
    if (!container) return;

    const existingCards = container.querySelectorAll('.branch-card');
    if (existingCards.length > 0) {
        existingCards.forEach(card => {
            const cardRegion = card.getAttribute('data-region') || '';
            const shouldShow = region === 'all' || cardRegion === region;
            card.hidden = !shouldShow;
            card.style.display = shouldShow ? '' : 'none';
            if (shouldShow) {
                card.style.opacity = '1';
                card.style.transform = 'translateY(0)';
            }
        });
        return;
    }

    const filteredBranches = region === 'all'
        ? branches
        : branches.filter(branch => branch.address.startsWith(region) || branch.name.includes(region));

    container.innerHTML = filteredBranches.map(branch => {
        const city = branch.address.startsWith('台北市') ? '台北市' : '新北市';
        const telHref = `tel:${branch.phone.replace(/-/g, '')}`;
        const hasDualGov = Boolean(branch.ltcLink && branch.disabilityLink);
        let govButtonsHtml = '';

        if (hasDualGov) {
            govButtonsHtml = `
                <a href="${branch.ltcLink}" target="_blank" rel="noopener noreferrer" class="branch-btn branch-btn-gov">
                    <i data-lucide="shield-check" aria-hidden="true"></i>
                    <span>長照輔具特約</span>
                </a>
                <a href="${branch.disabilityLink}" target="_blank" rel="noopener noreferrer" class="branch-btn branch-btn-gov">
                    <i data-lucide="shield-check" aria-hidden="true"></i>
                    <span>身障輔具特約</span>
                </a>
            `;
        } else if (branch.ltcLink) {
            govButtonsHtml = `
                <a href="${branch.ltcLink}" target="_blank" rel="noopener noreferrer" class="branch-btn branch-btn-gov">
                    <i data-lucide="shield-check" aria-hidden="true"></i>
                    <span>長照輔具特約</span>
                </a>
            `;
        } else {
            govButtonsHtml = `
                <a href="https://script.google.com/macros/s/AKfycbwv4YNNIMU_9Ch-h_VXpYQruBQfZbvKO_XoQGFj9us-mY2RVETAu1gnHjZcXKcfWnow/exec" target="_blank" rel="noopener noreferrer" class="branch-btn branch-btn-gov" data-gov-verify="true">
                    <i data-lucide="shield-check" aria-hidden="true"></i>
                    <span>政府特約查詢</span>
                </a>
            `;
        }

        return `
        <div class="branch-card" data-region="${city}">
            <div class="branch-card-top">
                <span class="branch-region-tag">${city}</span>
                <h3>${branch.name}</h3>
            </div>
            <p class="branch-address">
                <i data-lucide="map-pin" aria-hidden="true"></i>
                <span>${branch.address}</span>
            </p>
            <div class="branch-actions${hasDualGov ? ' has-dual-gov' : ''}">
                <a href="${telHref}" class="branch-btn branch-btn-map">
                    <i data-lucide="phone" aria-hidden="true"></i>
                    <span>客服電話</span>
                </a>
                ${govButtonsHtml}
            </div>
        </div>
    `;
    }).join('');

    if (typeof renderLucideIcons === 'function') {
        renderLucideIcons();
    }
}

// 頁面切換功能
function showPage(pageId) {
    // 隱藏所有頁面
    const pages = document.querySelectorAll('.page');
    pages.forEach(page => {
        page.classList.remove('active');
    });

    // 顯示指定頁面
    const targetPage = document.getElementById(pageId);
    if (targetPage) {
        targetPage.classList.add('active');
        // 更新 URL hash，但不觸發 hashchange 事件（避免無限迴圈）
        if (window.location.hash.substring(1) !== pageId) {
            history.pushState(null, null, `#${pageId}`);
        }
    }

    // 更新導航狀態
    updateNavigation(pageId);

    // 切換至客戶評價頁時立即重算 Facebook 嵌入寬度，避免手機右側切邊
    if (pageId === 'credit' && typeof syncFacebookEmbedWidth === 'function') {
        window.requestAnimationFrame(syncFacebookEmbedWidth);
    }

    // 關閉移動端菜單
    closeMenu();

    // 滾動到頂部
    window.scrollTo({ top: 0, behavior: 'smooth' });
}

// 處理 Hash 變更
function handleHashChange() {
    const hash = window.location.hash.substring(1); // 移除 #
    if (hash) {
        showPage(hash);
    } else {
        showPage('home'); // 默認首頁
    }
}

// 更新導航狀態
let lastActivePageId = null;
function updateNavigation(activePageId) {
    if (lastActivePageId === activePageId) return;
    lastActivePageId = activePageId;

    // 移除所有導航項目的active狀態
    const navItems = document.querySelectorAll('nav a');
    navItems.forEach(item => {
        item.classList.toggle('active', item.id === `nav-${activePageId}`);
    });
}

// 初始化 Lucide Icons（供 Header 與 #home 使用）
function renderLucideIcons() {
    if (typeof lucide !== 'undefined' && typeof lucide.createIcons === 'function') {
        lucide.createIcons({
            attrs: {
                'stroke-width': 1.85
            }
        });
    }
}

// 移動端菜單切換
function toggleMenu(event) {
    if (event && typeof event.stopPropagation === 'function') {
        event.stopPropagation();
    }

    const navMenu = document.getElementById('nav-menu');
    const menuIcon = document.getElementById('menu-icon');
    const menuToggle = document.querySelector('.menu-toggle');

    if (!navMenu) return;
    navMenu.classList.toggle('show');
    const isOpen = navMenu.classList.contains('show');

    if (menuIcon) {
        menuIcon.innerHTML = isOpen
            ? '<i data-lucide="x" aria-hidden="true"></i>'
            : '<i data-lucide="menu" aria-hidden="true"></i>';
        renderLucideIcons();
    }
    if (menuToggle) {
        menuToggle.setAttribute('aria-expanded', String(isOpen));
        menuToggle.setAttribute('aria-label', isOpen ? '關閉選單' : '開啟選單');
    }
}

// 關閉移動端菜單
function closeMenu() {
    const navMenu = document.getElementById('nav-menu');
    const menuIcon = document.getElementById('menu-icon');
    const menuToggle = document.querySelector('.menu-toggle');

    const wasOpen = navMenu && navMenu.classList.contains('show');
    if (wasOpen) {
        navMenu.classList.remove('show');
    }
    if (wasOpen && menuIcon) {
        menuIcon.innerHTML = '<i data-lucide="menu" aria-hidden="true"></i>';
        renderLucideIcons();
    }
    if (wasOpen && menuToggle) {
        menuToggle.setAttribute('aria-expanded', 'false');
        menuToggle.setAttribute('aria-label', '開啟選單');
    }
}

// 平滑滾動到指定元素
function scrollToElement(elementId) {
    const element = document.getElementById(elementId);
    if (element) {
        element.scrollIntoView({
            behavior: 'smooth',
            block: 'start'
        });
    }
}

// 處理外部鏈接點擊
function handleExternalLink(url) {
    window.open(url, '_blank', 'noopener,noreferrer');
}

// 處理電話撥打
function makeCall(phoneNumber) {
    window.location.href = `tel:${phoneNumber}`;
}

// 工具函數：格式化電話號碼
function formatPhoneNumber(phone) {
    return phone.replace(/(\d{4})(\d{3})(\d{3})/, '$1-$2-$3');
}

// 工具函數：復制文本到剪貼板
async function copyToClipboard(text) {
    try {
        await navigator.clipboard.writeText(text);
        // 可以添加提示訊息
        showMessage('已複製到剪貼板！');
    } catch (err) {
        console.error('複製失敗:', err);
    }
}

// 顯示臨時訊息
function showMessage(message, type = 'success') {
    const messageEl = document.createElement('div');
    messageEl.textContent = message;
    messageEl.style.cssText = `
        position: fixed;
        top: 20px;
        right: 20px;
        background: ${type === 'success' ? '#2ecc71' : '#e74c3c'};
        color: white;
        padding: 1rem 2rem;
        border-radius: 5px;
        z-index: 10000;
        animation: slideInRight 0.3s ease;
    `;

    document.body.appendChild(messageEl);

    setTimeout(() => {
        messageEl.style.animation = 'slideOutRight 0.3s ease';
        setTimeout(() => {
            if (messageEl.parentNode) {
                document.body.removeChild(messageEl);
            }
        }, 300);
    }, 3000);
}

// 動畫觀察器（用於頁面滾動動畫）
const observerOptions = {
    threshold: 0.1,
    rootMargin: '0px 0px -50px 0px'
};

const observer = new IntersectionObserver(function (entries) {
    entries.forEach(entry => {
        if (entry.isIntersecting) {
            entry.target.style.opacity = '1';
            entry.target.style.transform = 'translateY(0)';
        }
    });
}, observerOptions);

// 輪播圖類別
class Carousel {
    constructor(id, totalSlides) {
        this.id = id;
        this.totalSlides = totalSlides;
        this.currentSlide = 0;
        this.container = document.getElementById(id);
        this.photoContainer = this.container ? this.container.querySelector('.photo-container') : null;
        this.dots = this.container ? this.container.querySelectorAll('.dot') : [];

        if (this.container) {
            this.init();
        }
    }

    init() {
        let startX = 0;
        let startY = 0;
        let isScrolling = false;

        this.container.addEventListener('touchstart', (e) => {
            startX = e.touches[0].clientX;
            startY = e.touches[0].clientY;
            isScrolling = false;
        });

        this.container.addEventListener('touchmove', (e) => {
            if (!startX || !startY) return;

            const currentX = e.touches[0].clientX;
            const currentY = e.touches[0].clientY;
            const diffX = startX - currentX;
            const diffY = startY - currentY;

            if (Math.abs(diffX) > Math.abs(diffY)) {
                isScrolling = true;
                e.preventDefault();
            }
        });

        this.container.addEventListener('touchend', (e) => {
            if (!startX || !isScrolling) return;

            const endX = e.changedTouches[0].clientX;
            const diffX = startX - endX;

            if (Math.abs(diffX) > 50) {
                if (diffX > 0) {
                    this.changeSlide(1);
                } else {
                    this.changeSlide(-1);
                }
            }

            startX = 0;
            startY = 0;
            isScrolling = false;
        });
    }

    changeSlide(direction) {
        this.currentSlide += direction;

        if (this.currentSlide >= this.totalSlides) {
            this.currentSlide = 0;
        } else if (this.currentSlide < 0) {
            this.currentSlide = this.totalSlides - 1;
        }

        this.update();
    }

    goToSlide(slideIndex) {
        this.currentSlide = slideIndex;
        this.update();
    }

    update() {
        if (!this.photoContainer) return;
        const translateX = -this.currentSlide * 100;
        this.photoContainer.style.transform = `translateX(${translateX}%)`;

        if (this.dots.length) {
            this.dots.forEach((dot, index) => {
                dot.classList.toggle('active', index === this.currentSlide);
            });
        }
    }
}

// 初始化所有輪播圖
let detectorCarousel;
let certCarousel;
let handrailCarousel;
let rampCarousel;
let thresholdCarousel;
let evalCarousel;

function initAllCarousels() {
    detectorCarousel = new Carousel('carousel', 3);
    certCarousel = new Carousel('certCarousel', 4);
    handrailCarousel = new Carousel('handrailCarousel', 2);
    rampCarousel = new Carousel('rampCarousel', 2);
    thresholdCarousel = new Carousel('thresholdCarousel', 2);
    evalCarousel = new Carousel('evalCarousel', 2);
}

// 為了相容 HTML 上的 onclick 事件，定義全域函數
function changeSlide(direction) {
    if (detectorCarousel) detectorCarousel.changeSlide(direction);
}

function goToSlide(slideIndex) {
    if (detectorCarousel) detectorCarousel.goToSlide(slideIndex);
}

function changeCertSlide(direction) {
    if (certCarousel) certCarousel.changeSlide(direction);
}

function goToCertSlide(slideIndex) {
    if (certCarousel) certCarousel.goToSlide(slideIndex);
}

function changeHandrailSlide(direction) {
    if (handrailCarousel) handrailCarousel.changeSlide(direction);
}

function goToHandrailSlide(slideIndex) {
    if (handrailCarousel) handrailCarousel.goToSlide(slideIndex);
}

function changeRampSlide(direction) {
    if (rampCarousel) rampCarousel.changeSlide(direction);
}

function goToRampSlide(slideIndex) {
    if (rampCarousel) rampCarousel.goToSlide(slideIndex);
}

function changeThresholdSlide(direction) {
    if (thresholdCarousel) thresholdCarousel.changeSlide(direction);
}

function goToThresholdSlide(slideIndex) {
    if (thresholdCarousel) thresholdCarousel.goToSlide(slideIndex);
}

function changeEvalSlide(direction) {
    if (evalCarousel) evalCarousel.changeSlide(direction);
}

function goToEvalSlide(slideIndex) {
    if (evalCarousel) evalCarousel.goToSlide(slideIndex);
}

// 燈箱放大功能
function initLightbox() {
    const images = document.querySelectorAll('.zoomable');
    images.forEach(img => {
        img.addEventListener('click', function () {
            openLightbox(this.src);
        });
    });

    // ESC 鍵關閉燈箱
    document.addEventListener('keydown', function (e) {
        if (e.key === 'Escape') {
            closeLightbox();
        }
    });
}

function openLightbox(src) {
    const lightbox = document.getElementById('lightbox');
    const lightboxImg = document.getElementById('lightbox-img');
    if (!lightbox || !lightboxImg) return;

    lightboxImg.src = src;
    lightbox.classList.add('show');
    document.body.style.overflow = 'hidden'; // 禁止背景滾動
}

function closeLightbox() {
    const lightbox = document.getElementById('lightbox');
    if (!lightbox) return;

    lightbox.classList.remove('show');
    document.body.style.overflow = ''; // 恢復背景滾動
}

// 頁面載入完成後的初始化
document.addEventListener('DOMContentLoaded', function () {
    // 渲染分店資訊
    renderBranches();

    // 處理初始 Hash
    handleHashChange();

    // 監聽 Hash 變更
    window.addEventListener('hashchange', handleHashChange);

    // 初始化輪播圖
    initAllCarousels();

    // 初始化燈箱功能
    initLightbox();

    // 初始化 Lucide 圖示
    renderLucideIcons();

    // 為所有CTA按鈕添加點擊事件
    const ctaButtons = document.querySelectorAll('.cta-button');
    ctaButtons.forEach(button => {
        button.addEventListener('click', function () {
            showPage('contact');
        });
    });

    // 為移動端菜單項目添加點擊關閉功能
    const navLinks = document.querySelectorAll('nav a');
    navLinks.forEach(link => {
        link.addEventListener('click', function () {
            // 延遲關閉菜單，確保頁面切換動畫完成
            setTimeout(() => {
                closeMenu();
            }, 100);
        });
    });

    // 點擊頁面其他地方關閉移動端菜單
    document.addEventListener('click', function (event) {
        const navMenu = document.getElementById('nav-menu');
        const menuToggle = document.querySelector('.menu-toggle');
        const nav = document.querySelector('nav');

        if (!navMenu || !navMenu.classList.contains('show')) return;
        // 如果點擊的元素已被移除（例如剛切換完圖示）或在選單／按鈕內部，則不關閉
        if (!document.body.contains(event.target)) return;
        if ((nav && nav.contains(event.target)) || (menuToggle && menuToggle.contains(event.target))) {
            return;
        }
        closeMenu();
    });

    // 監聽窗口大小變化
    window.addEventListener('resize', function () {
        // 如果窗口變大，關閉移動端菜單
        if (window.innerWidth > 1024) {
            closeMenu();
        }
    });

    // 捲動時切換頁首狀態（不附加厚重陰影）
    let scrollTicking = false;
    window.addEventListener('scroll', function () {
        if (!scrollTicking) {
            window.requestAnimationFrame(function () {
                const header = document.querySelector('header');
                const scrollTop = window.pageYOffset || document.documentElement.scrollTop;
                const scrollThreshold = window.innerWidth <= 768 ? 10 : 50;

                if (header) {
                    header.classList.toggle('is-scrolled', scrollTop > scrollThreshold);
                }
                scrollTicking = false;
            });
            scrollTicking = true;
        }
    });

    // 當頁面載入後觀察所有需要動畫的元素
    // 注意：branch-card 是動態生成的，所以這裡可能選不到，需要改進
    // 解決方案：使用 MutationObserver 或在 renderBranches 後觀察
    const staticAnimateElements = document.querySelectorAll('.feature-card, .contact-item');
    staticAnimateElements.forEach(el => {
        el.style.opacity = '0';
        el.style.transform = 'translateY(30px)';
        el.style.transition = 'opacity 0.6s ease, transform 0.6s ease';
        observer.observe(el);
    });

    // 觀察動態生成的 branch-card
    const branchCards = document.querySelectorAll('.branch-card');
    branchCards.forEach(el => {
        el.style.opacity = '0';
        el.style.transform = 'translateY(30px)';
        el.style.transition = 'opacity 0.6s ease, transform 0.6s ease';
        observer.observe(el);
    });

    // CSS動畫樣式（通過JavaScript添加）
    const style = document.createElement('style');
    style.textContent = `
        @keyframes slideInRight {
            from { transform: translateX(100%); opacity: 0; }
            to { transform: translateX(0); opacity: 1; }
        }
        
        @keyframes slideOutRight {
            from { transform: translateX(0); opacity: 1; }
            to { transform: translateX(100%); opacity: 0; }
        }
    `;
    document.head.appendChild(style);
});

// 鍵盤導航支持
document.addEventListener('keydown', function (event) {
    // ESC鍵關閉移動端菜單
    if (event.key === 'Escape') {
        closeMenu();
    }

    // Enter鍵激活聚焦的按鈕
    if (event.key === 'Enter' && event.target.tagName === 'BUTTON') {
        event.target.click();
    }
});

// 分店地區篩選 Tabs 初始化（僅作用於 #branches，不影響其他既有腳本）
document.addEventListener('DOMContentLoaded', function () {
    const tabs = document.querySelectorAll('#branches .branch-tab');
    if (!tabs.length) return;

    tabs.forEach(tab => {
        tab.addEventListener('click', function () {
            const region = this.getAttribute('data-region') || 'all';
            tabs.forEach(btn => {
                const isActive = btn === this;
                btn.classList.toggle('active', isActive);
                btn.setAttribute('aria-pressed', String(isActive));
            });
            renderBranches(region);
        });
    });
});

// ==========================================================================
// #branches 政府特約查詢：一鍵複製「城安」＋ 引導彈窗邏輯（獨立模組）
// ==========================================================================
async function copyGovKeyword(keyword) {
    // 優先使用現代 Clipboard API
    if (navigator.clipboard && typeof navigator.clipboard.writeText === 'function') {
        try {
            await navigator.clipboard.writeText(keyword);
            return true;
        } catch (err) {
            // 非 HTTPS 或權限受限時降級至 textarea 備援
        }
    }

    // 備援方案：隱藏 textarea + execCommand('copy')
    try {
        const textarea = document.createElement('textarea');
        textarea.value = keyword;
        textarea.setAttribute('readonly', '');
        textarea.style.position = 'fixed';
        textarea.style.top = '-9999px';
        textarea.style.left = '-9999px';
        textarea.style.opacity = '0';
        document.body.appendChild(textarea);
        textarea.focus();
        textarea.select();
        textarea.setSelectionRange(0, textarea.value.length);
        const copied = document.execCommand('copy');
        document.body.removeChild(textarea);
        return Boolean(copied);
    } catch (err) {
        return false;
    }
}

document.addEventListener('DOMContentLoaded', function () {
    const modal = document.getElementById('gov-verify-modal');
    if (!modal) return;

    const closeBtn = document.getElementById('gov-modal-close');
    const statusBadge = document.getElementById('gov-verify-status');
    const statusIcon = document.getElementById('gov-verify-status-icon');
    const statusText = document.getElementById('gov-verify-status-text');
    const recopyBtn = document.getElementById('gov-recopy-btn');
    const goBtn = document.getElementById('gov-go-btn');
    const branchesContainer = document.getElementById('branches-container');
    const GOV_KEYWORD = '城安';
    let recopyResetTimer = null;

    function updateStatusUI(copied) {
        if (!statusBadge || !statusText || !statusIcon) return;
        statusBadge.classList.toggle('is-fallback', !copied);
        statusText.textContent = copied ? '已自動為您複製關鍵字' : '請點擊下方複製關鍵字';
        statusIcon.innerHTML = copied
            ? '<i data-lucide="check" aria-hidden="true"></i>'
            : '<i data-lucide="info" aria-hidden="true"></i>';
    }

    function resetRecopyBtn() {
        if (recopyResetTimer) {
            clearTimeout(recopyResetTimer);
            recopyResetTimer = null;
        }
        if (recopyBtn) {
            recopyBtn.classList.remove('is-copied');
            recopyBtn.innerHTML = '<i data-lucide="copy" aria-hidden="true"></i><span>重新複製</span>';
        }
    }

    async function openGovVerifyModal() {
        resetRecopyBtn();
        const copied = await copyGovKeyword(GOV_KEYWORD);
        updateStatusUI(copied);
        modal.classList.add('show');
        modal.setAttribute('aria-hidden', 'false');
        document.body.style.overflow = 'hidden';
        if (typeof renderLucideIcons === 'function') {
            renderLucideIcons();
        }
    }

    function closeGovVerifyModal() {
        if (!modal.classList.contains('show')) return;
        modal.classList.remove('show');
        modal.setAttribute('aria-hidden', 'true');
        document.body.style.overflow = '';
        resetRecopyBtn();
    }

    // 事件委派：確保切換縣市篩選 Tabs 重繪卡片後仍正常觸發
    if (branchesContainer) {
        branchesContainer.addEventListener('click', function (event) {
            const trigger = event.target.closest('[data-gov-verify="true"]');
            if (!trigger) return;
            event.preventDefault();
            openGovVerifyModal();
        });
    }

    // 備用「重新複製」按鈕
    if (recopyBtn) {
        recopyBtn.addEventListener('click', async function () {
            const copied = await copyGovKeyword(GOV_KEYWORD);
            if (copied) {
                updateStatusUI(true);
                recopyBtn.classList.add('is-copied');
                recopyBtn.innerHTML = '<span>已複製</span><i data-lucide="check" aria-hidden="true"></i>';
                if (typeof renderLucideIcons === 'function') {
                    renderLucideIcons();
                }
                if (recopyResetTimer) clearTimeout(recopyResetTimer);
                recopyResetTimer = setTimeout(() => {
                    resetRecopyBtn();
                    if (typeof renderLucideIcons === 'function') {
                        renderLucideIcons();
                    }
                }, 2200);
            }
        });
    }

    if (closeBtn) {
        closeBtn.addEventListener('click', closeGovVerifyModal);
    }

    // 點擊遮罩背景關閉
    modal.addEventListener('click', function (event) {
        if (event.target === modal) {
            closeGovVerifyModal();
        }
    });

    // 點擊「立即前往官方查詢頁」另開新分頁並關閉彈窗
    if (goBtn) {
        goBtn.addEventListener('click', function () {
            setTimeout(closeGovVerifyModal, 120);
        });
    }

    // 按下 Esc 鍵關閉彈窗
    document.addEventListener('keydown', function (event) {
        if (event.key === 'Escape' && modal.classList.contains('show')) {
            closeGovVerifyModal();
        }
    });
});

// ==========================================================================
// 動態重算嵌入式 Facebook 粉專 iframe 寬度（根治手機版右側切邊）
// ==========================================================================
function syncFacebookEmbedWidth() {
    const iframe = document.querySelector('#credit .facebook-iframe');
    if (!iframe || !iframe.parentElement) return;

    const parentWidth = iframe.parentElement.clientWidth;
    if (!parentWidth || parentWidth <= 0) return;

    const containerWidth = Math.min(500, Math.max(180, Math.floor(parentWidth)));
    const currentWidthAttr = parseInt(iframe.getAttribute('width') || '0', 10);

    iframe.setAttribute('width', String(containerWidth));
    iframe.style.width = `${containerWidth}px`;

    try {
        const currentSrc = iframe.getAttribute('src') || '';
        if (!currentSrc) return;
        const url = new URL(currentSrc);
        const paramWidth = parseInt(url.searchParams.get('width') || '0', 10);
        if (paramWidth !== containerWidth || currentWidthAttr !== containerWidth) {
            url.searchParams.set('width', String(containerWidth));
            const nextSrc = url.toString();
            if (nextSrc !== currentSrc) {
                iframe.setAttribute('src', nextSrc);
            }
        }
    } catch (err) {
        // 若 URL 解析失敗，至少保留寬度屬性與樣式同步
    }
}

document.addEventListener('DOMContentLoaded', function () {
    syncFacebookEmbedWidth();

    let fbResizeTimer = null;
    function scheduleFacebookResize(delay) {
        if (fbResizeTimer) clearTimeout(fbResizeTimer);
        fbResizeTimer = setTimeout(syncFacebookEmbedWidth, delay);
    }

    window.addEventListener('orientationchange', function () {
        scheduleFacebookResize(200);
    });

    window.addEventListener('resize', function () {
        scheduleFacebookResize(220);
    });
});


// ==========================================================================
// 手機版字體大小調整工具（標準 / 大 / 特大，記憶於 localStorage）
// ==========================================================================
document.addEventListener('DOMContentLoaded', function () {
    const fontBtns = document.querySelectorAll('.mobile-font-btn');
    if (!fontBtns.length) return;

    const STORAGE_KEY = 'chengann_mobile_font_v2';
    const root = document.documentElement;

    function applyMobileFontSize(size) {
        const validSize = (size === 'md' || size === 'xl') ? size : 'lg';
        root.classList.remove('mobile-font-lg', 'mobile-font-xl');
        if (validSize === 'lg') {
            root.classList.add('mobile-font-lg');
        } else if (validSize === 'xl') {
            root.classList.add('mobile-font-xl');
        }

        fontBtns.forEach(btn => {
            const isActive = btn.getAttribute('data-font-size') === validSize;
            btn.classList.toggle('active', isActive);
            btn.setAttribute('aria-pressed', String(isActive));
        });

        try {
            localStorage.setItem(STORAGE_KEY, validSize);
        } catch (err) {
            // 隱私瀏覽模式無法寫入 localStorage 時忽略
        }
    }

    let savedSize = 'lg';
    try {
        savedSize = localStorage.getItem(STORAGE_KEY) || 'lg';
    } catch (err) {
        savedSize = 'lg';
    }
    applyMobileFontSize(savedSize);

    fontBtns.forEach(btn => {
        btn.addEventListener('click', function () {
            applyMobileFontSize(this.getAttribute('data-font-size'));
        });
    });
});


// ==========================================================================
// 手機版底部聯絡列：滑動時自動下滑隱藏，靜止後柔和浮現
// ==========================================================================
document.addEventListener('DOMContentLoaded', function () {
    const stickyBar = document.querySelector('.mobile-sticky-bar');
    if (!stickyBar) return;

    let scrollStopTimer = null;
    let lastScrollY = window.scrollY || window.pageYOffset || 0;

    function showStickyBar() {
        stickyBar.classList.remove('is-scrolling-hidden');
    }

    function onMobileScroll() {
        if (window.innerWidth > 768) {
            showStickyBar();
            return;
        }

        const currentY = window.scrollY || window.pageYOffset || 0;
        if (Math.abs(currentY - lastScrollY) > 2) {
            stickyBar.classList.add('is-scrolling-hidden');
        }
        lastScrollY = currentY;

        if (scrollStopTimer) clearTimeout(scrollStopTimer);
        scrollStopTimer = setTimeout(showStickyBar, 500);
    }

    window.addEventListener('scroll', onMobileScroll, { passive: true });
    window.addEventListener('resize', function () {
        if (window.innerWidth > 768) {
            if (scrollStopTimer) clearTimeout(scrollStopTimer);
            showStickyBar();
        }
    });
});
