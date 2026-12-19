**index.htm1**
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover" />
  <meta name="theme-color" content="#f7faf8" />
  <title>CareLog</title>

  <style>
    :root {
      --background: #f7faf8;
      --surface: #ffffff;
      --primary: #87aa96;
      --primary-dark: #5f8070;
      --primary-soft: #edf5f1;
      --text: #202622;
      --muted: #7a847f;
      --line: #e8eeea;
      --warning: #c77d3c;
      --warning-soft: #fff5ea;
      --shadow: 0 8px 28px rgba(58, 91, 74, 0.07);
      --radius: 20px;
    }

    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      min-height: 100vh;
      background:
        radial-gradient(circle at top right, rgba(183, 211, 196, 0.22), transparent 240px),
        var(--background);
      color: var(--text);
      font-family: -apple-system, BlinkMacSystemFont, "Apple SD Gothic Neo",
        "Noto Sans KR", "Malgun Gothic", sans-serif;
      -webkit-font-smoothing: antialiased;
    }

    button,
    input,
    select {
      font: inherit;
    }

    button {
      cursor: pointer;
    }

    .app {
      width: 100%;
      max-width: 430px;
      min-height: 100vh;
      margin: 0 auto;
      padding:
        max(20px, env(safe-area-inset-top))
        20px
        calc(96px + env(safe-area-inset-bottom));
    }

    .header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 22px;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .brand-mark {
      display: grid;
      width: 42px;
      height: 42px;
      place-items: center;
      border-radius: 14px;
      background: var(--primary-soft);
      color: var(--primary-dark);
      font-size: 20px;
      font-weight: 800;
    }

    .brand-name {
      margin: 0;
      font-size: 23px;
      letter-spacing: -0.5px;
    }

    .profile-button {
      width: 42px;
      height: 42px;
      border: 1px solid var(--line);
      border-radius: 50%;
      background: var(--surface);
      color: var(--primary-dark);
      font-size: 14px;
      font-weight: 700;
    }

    .summary {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 12px;
      margin-bottom: 28px;
    }

    .summary-card {
      min-height: 112px;
      padding: 18px;
      border: 1px solid rgba(232, 238, 234, 0.9);
      border-radius: var(--radius);
      background: rgba(255, 255, 255, 0.92);
      box-shadow: var(--shadow);
    }

    .summary-card.warning {
      background: var(--warning-soft);
      border-color: #f7eadb;
    }

    .summary-label {
      display: block;
      margin-bottom: 10px;
      color: var(--muted);
      font-size: 13px;
      font-weight: 600;
    }

    .summary-value {
      font-size: 30px;
      font-weight: 800;
      letter-spacing: -1px;
    }

    .summary-value small {
      margin-left: 3px;
      color: var(--muted);
      font-size: 14px;
      font-weight: 600;
    }

    .section-heading {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin: 0 2px 12px;
    }

    .section-heading h2 {
      margin: 0;
      font-size: 18px;
      letter-spacing: -0.3px;
    }

    .section-heading span {
      color: var(--muted);
      font-size: 13px;
    }

    .product-list {
      display: grid;
      gap: 12px;
    }

    .product-card {
      display: grid;
      grid-template-columns: 52px minmax(0, 1fr) auto;
      align-items: center;
      gap: 13px;
      min-height: 92px;
      padding: 14px;
      border: 1px solid var(--line);
      border-radius: 18px;
      background: var(--surface);
      box-shadow: 0 5px 20px rgba(58, 91, 74, 0.04);
    }

    .product-icon {
      display: grid;
      width: 52px;
      height: 52px;
      place-items: center;
      border-radius: 16px;
      background: var(--primary-soft);
      font-size: 25px;
    }

    .product-info {
      min-width: 0;
    }

    .product-name {
      margin: 0 0 7px;
      overflow: hidden;
      font-size: 16px;
      text-overflow: ellipsis;
      white-space: nowrap;
    }

    .product-meta {
      display: flex;
      flex-wrap: wrap;
      gap: 5px;
      color: var(--muted);
      font-size: 12px;
      line-height: 1.4;
    }

    .product-meta span {
      display: inline-flex;
      align-items: center;
    }

    .product-meta span + span::before {
      content: "";
      width: 3px;
      height: 3px;
      margin-right: 5px;
      border-radius: 50%;
      background: #b9c3bd;
    }

    .status {
      align-self: start;
      margin-top: 3px;
      padding: 6px 8px;
      border-radius: 999px;
      background: var(--primary-soft);
      color: var(--primary-dark);
      font-size: 11px;
      font-weight: 700;
      white-space: nowrap;
    }

    .status.near {
      background: var(--warning-soft);
      color: var(--warning);
    }

    .empty-state {
      display: none;
      padding: 38px 20px;
      border: 1px dashed #cad8d0;
      border-radius: var(--radius);
      background: var(--surface);
      text-align: center;
      color: var(--muted);
    }

    .fab {
      position: fixed;
      right: max(20px, calc((100vw - 430px) / 2 + 20px));
      bottom: calc(20px + env(safe-area-inset-bottom));
      display: flex;
      align-items: center;
      gap: 8px;
      height: 56px;
      padding: 0 20px;
      border: 0;
      border-radius: 18px;
      background: var(--primary-dark);
      box-shadow: 0 12px 30px rgba(95, 128, 112, 0.28);
      color: #fff;
      font-size: 15px;
      font-weight: 800;
    }

    .fab-plus {
      font-size: 24px;
      line-height: 1;
    }

    .modal-backdrop {
      position: fixed;
      inset: 0;
      z-index: 10;
      display: none;
      align-items: flex-end;
      background: rgba(32, 38, 34, 0.28);
      backdrop-filter: blur(3px);
    }

    .modal-backdrop.open {
      display: flex;
    }

    .modal {
      width: 100%;
      max-width: 430px;
      max-height: 88vh;
      margin: 0 auto;
      overflow-y: auto;
      padding:
        10px 20px
        calc(24px + env(safe-area-inset-bottom));
      border-radius: 24px 24px 0 0;
      background: var(--surface);
      box-shadow: 0 -12px 40px rgba(32, 38, 34, 0.12);
    }

    .modal-handle {
      width: 42px;
      height: 5px;
      margin: 0 auto 18px;
      border-radius: 99px;
      background: #dde5e0;
    }

    .modal-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 18px;
    }

    .modal-header h2 {
      margin: 0;
      font-size: 20px;
    }

    .close-button {
      width: 36px;
      height: 36px;
      border: 0;
      border-radius: 50%;
      background: var(--primary-soft);
      color: var(--primary-dark);
      font-size: 19px;
    }

    .form-group {
      margin-bottom: 14px;
    }

    .form-group label {
      display: block;
      margin: 0 0 7px 2px;
      color: var(--text);
      font-size: 13px;
      font-weight: 700;
    }

    .form-group input,
    .form-group select {
      width: 100%;
      height: 50px;
      border: 1px solid var(--line);
      border-radius: 14px;
      outline: none;
      background: #fafcfb;
      color: var(--text);
      padding: 0 14px;
    }

    .form-group input:focus,
    .form-group select:focus {
      border-color: var(--primary);
      box-shadow: 0 0 0 3px var(--primary-soft);
    }

    .submit-button {
      width: 100%;
      height: 54px;
      margin-top: 4px;
      border: 0;
      border-radius: 16px;
      background: var(--primary-dark);
      color: #fff;
      font-weight: 800;
    }

    @media (min-height: 760px) {
      .app {
        padding-top: max(28px, env(safe-area-inset-top));
      }
    }

    @media (prefers-reduced-motion: no-preference) {
      .product-card {
        animation: appear 0.35s ease both;
      }

      .modal-backdrop.open .modal {
        animation: sheet 0.25s ease both;
      }

      @keyframes appear {
        from {
          opacity: 0;
          transform: translateY(6px);
        }
        to {
          opacity: 1;
          transform: translateY(0);
        }
      }

      @keyframes sheet {
        from {
          transform: translateY(30px);
          opacity: 0;
        }
        to {
          transform: translateY(0);
          opacity: 1;
        }
      }
    }
  </style>
</head>

<body>
  <main class="app">
    <header class="header">
      <div class="brand">
        <div class="brand-mark" aria-hidden="true">C</div>
        <h1 class="brand-name">CareLog</h1>
      </div>
      <button class="profile-button" type="button" aria-label="내 정보">나</button>
    </header>

    <section class="summary" aria-label="가전 관리 요약">
      <article class="summary-card">
        <span class="summary-label">등록된 가전</span>
        <div class="summary-value">
          <span id="totalCount">0</span><small>개</small>
        </div>
      </article>

      <article class="summary-card warning">
        <span class="summary-label">교체 임박</span>
        <div class="summary-value">
          <span id="nearCount">0</span><small>개</small>
        </div>
      </article>
    </section>

    <section>
      <div class="section-heading">
        <h2>내 가전</h2>
        <span id="listCount">총 0개</span>
      </div>

      <div class="product-list" id="productList"></div>
      <div class="empty-state" id="emptyState">
        아직 등록된 가전이 없어요.
      </div>
    </section>
  </main>

  <button class="fab" id="openModal" type="button">
    <span class="fab-plus" aria-hidden="true">+</span>
    <span>제품 추가</span>
  </button>

  <div class="modal-backdrop" id="modalBackdrop" role="dialog"
    aria-modal="true" aria-labelledby="modalTitle">
    <section class="modal">
      <div class="modal-handle"></div>

      <header class="modal-header">
        <h2 id="modalTitle">가전 등록</h2>
        <button class="close-button" id="closeModal" type="button" aria-label="닫기">×</button>
      </header>

      <form id="productForm">
        <div class="form-group">
          <label for="productName">제품명</label>
          <input id="productName" name="productName" type="text"
            placeholder="예: 거실 에어컨" required />
        </div>

        <div class="form-group">
          <label for="management">관리 항목</label>
          <select id="management" name="management" required>
            <option value="">선택해주세요</option>
            <option value="필터 교체">필터 교체</option>
            <option value="필터 세척">필터 세척</option>
            <option value="배수통 관리">배수통 관리</option>
            <option value="통세척">통세척</option>
            <option value="전원 점검">전원 점검</option>
          </select>
        </div>

        <div class="form-group">
          <label for="cycle">교체 주기</label>
          <select id="cycle" name="cycle" required>
            <option value="">선택해주세요</option>
            <option value="1개월">1개월마다</option>
            <option value="3개월">3개월마다</option>
            <option value="6개월">6개월마다</option>
            <option value="12개월">12개월마다</option>
          </select>
        </div>

        <button class="submit-button" type="submit">등록하기</button>
      </form>
    </section>
  </div>

  <script>
    const products = [
      {
        id: 1,
        name: "거실 공기청정기",
        management: "필터 교체",
        cycle: "6개월",
        nearReplacement: true,
        icon: "🌬️"
      },
      {
        id: 2,
        name: "주방 정수기",
        management: "필터 교체",
        cycle: "3개월",
        nearReplacement: true,
        icon: "💧"
      },
      {
        id: 3,
        name: "드럼 세탁기",
        management: "통세척",
        cycle: "1개월",
        nearReplacement: false,
        icon: "◉"
      }
    ];

    const productList = document.queryElementById("productList");
    const totalCount = document.getElementById("totalCount");
    const nearCount = document.getElementById("nearCount");
    const listCount = document.getElementById("listCount");
    const emptyState = document.getElementById("emptyState");
    const modalBackdrop = document.getElementById("modalBackdrop");
    const openModalButton = document.getElementById("openModal");
    const closeModalButton = document.getElementById("closeModal");
    const productForm = document.getElementById("productForm");
    const productNameInput = document.getElementById("productName");

    function renderProducts() {
      productList.innerHTML = "";

      products.forEach((product) => {
        const card = document.createElement("article");
        card.className = "product-card";

        card.innerHTML = `
          <div class="product-icon" aria-hidden="true">${product.icon}</div>
          <div class="product-info">
            <h3 class="product-name">${escapeHtml(product.name)}</h3>
            <div class="product-meta">
              <span>${escapeHtml(product.management)}</span>
              <span>${escapeHtml(product.cycle)} 주기</span>
            </div>
          </div>
          <span class="status ${product.nearReplacement ? "near" : ""}">
            ${product.nearReplacement ? "교체 임박" : "관리 중"}
          </span>
        `;

        productList.appendChild(card);
      });

      const upcomingCount = products.filter(
        (product) => product.nearReplacement
      ).length;

      totalCount.textContent = products.length;
      nearCount.textContent = upcomingCount;
      listCount.textContent = `총 ${products.length}개`;
      emptyState.style.display = products.length === 0 ? "block" : "none";
    }

    function escapeHtml(value) {
      const span = document.createElement("span");
      span.textContent = value;
      return span.innerHTML;
    }

    function openModal() {
      modalBackdrop.classList.add("open");
      document.body.style.overflow = "hidden";
      setTimeout(() => productNameInput.focus(), 50);
    }

    function closeModal() {
      modalBackdrop.classList.remove("open");
      document.body.style.overflow = "";
      productForm.reset();
    }

    openModalButton.addEventListener("click", openModal);
    closeModalButton.addEventListener("click", closeModal);

    modalBackdrop.addEventListener("click", (event) => {
      if (event.target === modalBackdrop) {
        closeModal();
      }
    });

    document.addEventListener("keydown", (event) => {
      if (event.key === "Escape" && modalBackdrop.classList.contains("open")) {
        closeModal();
      }
    });

    productForm.addEventListener("submit", (event) => {
      event.preventEvent();
    });

    renderProducts();
  </script>
</body>
</html>