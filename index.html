<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>새집 평면도 & 가구 배치 플래너</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Noto+Sans+KR:wght@400;500;600;700&display=swap" rel="stylesheet">
  <style>
    body {
      font-family: 'Inter', 'Noto Sans KR', sans-serif;
      overscroll-behavior: none;
    }
    /* 청사진(블루프린트) 스타일 모눈종이 배경 (1px = 1cm) */
    .canvas-grid {
      background-color: #f8fafc;
      background-image:
        linear-gradient(to right, rgba(59, 130, 246, 0.18) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(59, 130, 246, 0.18) 1px, transparent 1px),
        linear-gradient(to right, rgba(148, 163, 184, 0.18) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(148, 163, 184, 0.18) 1px, transparent 1px);
      background-size: 100px 100px, 100px 100px, 50px 50px, 50px 50px;
    }
    /* 리사이즈 핸들 스타일 */
    .resize-handle {
      position: absolute;
      width: 14px;
      height: 14px;
      background: #2563eb;
      border: 2px solid #ffffff;
      border-radius: 3px;
      box-shadow: 0 1px 4px rgba(15, 23, 42, 0.35);
      z-index: 50;
      touch-action: none;
    }
    .resize-handle:hover {
      background: #1d4ed8;
      transform: scale(1.2);
    }
    .handle-e {
      right: -7px;
      top: 50%;
      margin-top: -7px;
      cursor: ew-resize;
    }
    .handle-s {
      bottom: -7px;
      left: 50%;
      margin-left: -7px;
      cursor: ns-resize;
    }
    .handle-se {
      right: -7px;
      bottom: -7px;
      cursor: nwse-resize;
    }
    /* 레이어 pointer-events 제어 */
    #openingsLayer, #furnitureLayer {
      pointer-events: none;
    }
    #openingsLayer .canvas-item,
    #furnitureLayer .canvas-item {
      pointer-events: auto;
    }
    /* 줄자(측정) 모드일 때 커서 및 레이어 제어 */
    .ruler-active {
      cursor: crosshair !important;
    }
    .ruler-active .canvas-item {
      pointer-events: none !important;
    }
    /* 커스텀 스크롤바 */
    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: transparent;
    }
    ::-webkit-scrollbar-thumb {
      background: #cbd5e1;
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #94a3b8;
    }
  </style>
</head>
<body class="bg-slate-100 text-slate-800 h-screen flex flex-col overflow-hidden select-none">

  <!-- 상단 툴바 -->
  <header class="bg-white border-b border-slate-200 px-3 sm:px-4 py-2.5 flex flex-wrap items-center justify-between gap-2 z-30 shadow-sm">
    <div class="flex items-center gap-2.5">
      <div class="w-8 h-8 rounded-lg bg-blue-600 text-white flex items-center justify-center font-bold text-xs shadow-sm">
        2D
      </div>
      <div>
        <h1 class="text-sm sm:text-base font-bold text-slate-800 leading-tight">새집 평면도 & 가구 배치 플래너</h1>
        <p class="text-[11px] text-slate-500">방 · 가구 · 문(여닫이 방향 반전) · 창문 통합 배치 (1px = 1cm)</p>
      </div>
    </div>

    <div class="flex flex-wrap items-center gap-1.5 sm:gap-2">
      <!-- A안 / B안 배치 비교 탭 -->
      <div class="flex items-center bg-slate-100 rounded-lg border border-slate-200 p-0.5" title="배치안 비교">
        <button id="variantABtn" class="px-2 py-1 text-[11px] font-bold rounded-md bg-white text-blue-700 shadow-sm transition">A안</button>
        <button id="variantBBtn" class="px-2 py-1 text-[11px] font-bold rounded-md text-slate-500 hover:text-slate-700 transition">B안</button>
        <button id="copyVariantBtn" class="px-1.5 py-1 text-[10px] font-semibold text-slate-500 hover:text-blue-600 transition" title="현재 배치안을 다른 안으로 복사">복사⇄</button>
      </div>

      <!-- 실행 취소 / 다시 실행 -->
      <div class="flex items-center bg-slate-100 rounded-lg border border-slate-200 p-0.5">
        <button id="undoBtn" class="w-7 h-6 flex items-center justify-center text-slate-600 hover:bg-white rounded text-xs font-bold disabled:opacity-40" title="실행 취소 (Ctrl+Z)" disabled>↩</button>
        <button id="redoBtn" class="w-7 h-6 flex items-center justify-center text-slate-600 hover:bg-white rounded text-xs font-bold disabled:opacity-40" title="다시 실행 (Ctrl+Y)" disabled>↪</button>
      </div>

      <!-- 방·문/창문 잠금 -->
      <button id="toggleLockBtn" class="px-2.5 py-1.5 text-xs font-medium rounded-lg border border-slate-200 bg-white text-slate-700 hover:bg-slate-50 transition flex items-center gap-1" title="방과 문/창문 위치 고정">
        <span>🔓 잠금</span>
      </button>

      <!-- 줄자 (거리 측정) -->
      <button id="toggleRulerBtn" class="px-2.5 py-1.5 text-xs font-medium rounded-lg border border-slate-200 bg-white text-slate-700 hover:bg-slate-50 transition flex items-center gap-1" title="드래그해서 거리(cm) 측정">
        <span>📏 줄자</span>
      </button>

      <button id="topAddRoomBtn" class="px-2.5 py-1.5 text-xs font-semibold rounded-lg bg-emerald-600 text-white hover:bg-emerald-700 transition shadow-sm flex items-center gap-1">
        <span>+ 방 추가</span>
      </button>

      <button id="toggleSnapBtn" class="px-2.5 py-1.5 text-xs font-medium rounded-lg border border-blue-500 bg-blue-50 text-blue-700 hover:bg-blue-100 transition flex items-center gap-1">
        <span>🧲 그리드 스냅 (10cm)</span>
      </button>

      <div class="flex items-center bg-slate-100 rounded-lg border border-slate-200 p-0.5">
        <button id="zoomOutBtn" class="w-7 h-6 flex items-center justify-center text-slate-600 hover:bg-white rounded text-sm font-bold" title="축소">−</button>
        <span id="zoomLabel" class="px-2 text-xs font-semibold text-slate-700 min-w-[44px] text-center">80%</span>
        <button id="zoomInBtn" class="w-7 h-6 flex items-center justify-center text-slate-600 hover:bg-white rounded text-sm font-bold" title="확대">+</button>
      </div>

      <!-- 자동 저장 상태 표시 -->
      <span id="autoSaveStatus" class="hidden sm:inline-flex items-center text-[11px] font-medium text-emerald-700 bg-emerald-50 border border-emerald-200 px-2 py-1 rounded-lg">
        자동 저장됨
      </span>

      <!-- 수동 저장 / JSON 백업 / JSON 불러오기 -->
      <button id="manualSaveBtn" class="px-2.5 py-1.5 text-xs font-semibold rounded-lg border border-blue-200 bg-blue-50 text-blue-700 hover:bg-blue-100 transition" title="브라우저에 즉시 저장">
        💾 저장
      </button>
      <button id="exportJsonBtn" class="px-2.5 py-1.5 text-xs font-medium rounded-lg border border-slate-200 bg-white text-slate-700 hover:bg-slate-50 transition" title="현재 배치를 JSON 파일로 백업">
        📤 JSON 백업 저장
      </button>
      <button id="importJsonBtn" class="px-2.5 py-1.5 text-xs font-medium rounded-lg border border-slate-200 bg-white text-slate-700 hover:bg-slate-50 transition" title="백업한 JSON 파일 불러오기">
        📥 JSON 불러오기
      </button>
      <input id="importJsonInput" type="file" accept=".json,application/json" class="hidden" />

      <button id="resetBtn" class="px-2.5 py-1.5 text-xs font-medium rounded-lg border border-slate-200 bg-white text-slate-700 hover:bg-slate-50 transition">
        초기화
      </button>

      <button id="exportPngBtn" class="px-3 py-1.5 text-xs font-semibold rounded-lg bg-slate-900 text-white hover:bg-slate-800 transition shadow-sm flex items-center gap-1">
        <span>📷 PNG 저장</span>
      </button>
    </div>
  </header>

  <!-- 메인 레이아웃 -->
  <div class="flex-1 flex flex-col lg:flex-row overflow-hidden">

    <!-- 좌측 사이드바: 방 목록 / 문·창문 / 가구 추가 -->
    <aside id="leftSidebar" class="w-full lg:w-72 bg-white border-b lg:border-b-0 lg:border-r border-slate-200 flex flex-col overflow-hidden shrink-0 max-h-[34vh] lg:max-h-full transition-all">
      <div class="flex items-center border-b border-slate-200 bg-slate-50 px-1.5 py-1 gap-1">
        <div class="grid grid-cols-3 flex-1 gap-1">
          <button id="tabRoomsBtn" class="py-1.5 text-xs font-semibold rounded-md bg-white text-blue-700 shadow-sm">
            방 목록
          </button>
          <button id="tabOpeningsBtn" class="py-1.5 text-xs font-semibold rounded-md text-slate-500 hover:text-slate-700">
            문 / 창문
          </button>
          <button id="tabFurnitureBtn" class="py-1.5 text-xs font-semibold rounded-md text-slate-500 hover:text-slate-700">
            가구 추가
          </button>
        </div>
        <button id="toggleLeftSidebarBtn" type="button" class="lg:hidden px-2 py-1.5 text-xs font-bold text-slate-500 hover:text-slate-800 hover:bg-slate-200/70 rounded-md shrink-0" title="목록 접기/펼치기">
          ▲ 접기
        </button>
      </div>

      <div id="leftSidebarBody" class="flex-1 flex flex-col overflow-hidden">
      <!-- 방 목록 패널 -->
      <div id="panelRooms" class="flex-1 overflow-y-auto p-3 space-y-2">
        <div class="flex items-center justify-between px-1 mb-1">
          <span class="text-[11px] font-bold text-slate-400 uppercase">캔버스 내 방 선택</span>
          <span id="roomCountBadge" class="text-[10px] font-semibold bg-slate-100 text-slate-600 px-1.5 py-0.5 rounded-full">0</span>
        </div>
        <div id="roomsListContainer" class="space-y-1.5">
          <!-- JS 렌더링 -->
        </div>
        <button id="sidebarAddRoomBtn" class="w-full mt-2 py-2 text-xs font-semibold rounded-lg border border-dashed border-emerald-400 text-emerald-700 bg-emerald-50/50 hover:bg-emerald-50 transition">
          + 새 방 추가하기
        </button>
      </div>

      <!-- 문 / 창문 추가 패널 -->
      <div id="panelOpenings" class="flex-1 overflow-y-auto p-3 space-y-3 hidden">
        <p class="text-[11px] text-slate-500 px-1 leading-relaxed">
          벽 위에 배치한 뒤 우측 패널에서 <strong>회전</strong>·<strong>좌우 반전(경첩)</strong>·<strong>앞뒤 반전(여는 방향)</strong>으로 가구와 간섭 여부를 확인하세요.
        </p>

        <div class="space-y-1.5">
          <div class="text-[11px] font-bold text-slate-400 px-1 uppercase">문 추가</div>
          <div id="doorsCatalogContainer" class="grid grid-cols-1 gap-1.5"></div>
        </div>

        <div class="space-y-1.5 pt-1">
          <div class="text-[11px] font-bold text-slate-400 px-1 uppercase">창문 추가</div>
          <div id="windowsCatalogContainer" class="grid grid-cols-1 gap-1.5"></div>
        </div>

        <div class="space-y-1.5 pt-1">
          <div class="text-[11px] font-bold text-slate-400 px-1 uppercase">전기 / 설비 (콘센트·스위치)</div>
          <div id="fixturesCatalogContainer" class="grid grid-cols-1 gap-1.5"></div>
        </div>
      </div>

      <!-- 가구 추가 패널 -->
      <div id="panelFurniture" class="flex-1 overflow-y-auto p-3 space-y-2 hidden">
        <!-- 커스텀 가구 직접 추가 폼 -->
        <div class="p-2.5 rounded-xl bg-slate-50 border border-slate-200 space-y-2 mb-2">
          <div class="text-[11px] font-bold text-slate-700">✨ 새 가구 종류 직접 추가</div>
          <input id="customFurnName" type="text" placeholder="가구 이름 (예: 화장대, 캣타워)" class="w-full px-2 py-1.5 text-xs bg-white border border-slate-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500" />
          <div class="grid grid-cols-2 gap-1.5">
            <input id="customFurnW" type="number" min="10" max="600" placeholder="가로 (cm)" value="100" class="w-full px-2 py-1.5 text-xs bg-white border border-slate-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500" />
            <input id="customFurnH" type="number" min="10" max="600" placeholder="세로 (cm)" value="50" class="w-full px-2 py-1.5 text-xs bg-white border border-slate-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500" />
          </div>
          <div class="flex items-center gap-2">
            <input id="customFurnColor" type="color" value="#fbcfe8" class="w-8 h-7 p-0.5 border border-slate-300 rounded-md cursor-pointer shrink-0" />
            <button id="addCustomFurnBtn" type="button" class="flex-1 py-1.5 text-xs font-semibold rounded-lg bg-blue-600 text-white hover:bg-blue-700 transition shadow-sm">
              + 목록 등록 & 배치
            </button>
          </div>
        </div>

        <p class="text-[11px] text-slate-500 px-1 mb-2">
          클릭하면 <strong>선택된 방의 중앙</strong>(또는 캔버스 중앙)에 추가됩니다.
        </p>
        <div id="catalogContainer" class="grid grid-cols-1 gap-1.5">
          <!-- JS 렌더링 -->
        </div>
      </div>
      </div>
    </aside>

    <!-- 중앙: 2D 평면도 캔버스 -->
    <main id="canvasViewport" class="flex-1 overflow-auto bg-slate-200/70 relative flex items-start justify-start p-4">
      <div id="canvasBoard" class="canvas-grid relative bg-white shadow-xl border border-slate-300 rounded-xl shrink-0 origin-top-left" style="width: 1200px; height: 850px;">
        <!-- 방 레이어 (하단) -->
        <div id="roomsLayer" class="absolute inset-0 z-10"></div>
        <!-- 문/창문 레이어 (중간) -->
        <div id="openingsLayer" class="absolute inset-0 z-20"></div>
        <!-- 가구 레이어 (상단) -->
        <div id="furnitureLayer" class="absolute inset-0 z-30"></div>
        <!-- 줄자(거리 측정) 오버레이 레이어 -->
        <svg id="rulerOverlay" class="absolute inset-0 z-40 pointer-events-none" width="1200" height="850"></svg>
      </div>
    </main>

    <!-- 우측 사이드바: 선택 요소 속성 편집 -->
    <aside id="rightSidebar" class="w-full lg:w-72 bg-white border-t lg:border-t-0 lg:border-l border-slate-200 p-3 sm:p-4 flex flex-col gap-3 shrink-0 overflow-y-auto max-h-[36vh] lg:max-h-full transition-all">
      <div id="rightSidebarHeader" class="flex items-center justify-between border-b border-slate-100 pb-2 cursor-pointer lg:cursor-default">
        <div class="flex items-center gap-2">
          <h2 class="text-xs font-bold text-slate-700 uppercase tracking-wider">선택 속성</h2>
          <span id="selectionTypeBadge" class="text-[10px] font-semibold px-2 py-0.5 rounded-full bg-slate-100 text-slate-500">없음</span>
        </div>
        <button id="toggleRightSidebarBtn" type="button" class="lg:hidden px-2 py-1 text-xs font-bold text-slate-500 hover:text-slate-800 hover:bg-slate-100 rounded-md shrink-0" title="선택 속성 접기/펼치기">
          ▼ 접기
        </button>
      </div>

      <div id="rightSidebarBody" class="flex-1 flex flex-col gap-3.5 overflow-y-auto">
      <!-- 미선택 상태 -->
      <div id="emptyPropState" class="text-center py-8 text-slate-400 space-y-2">
        <div class="text-3xl">📐</div>
        <p class="text-xs leading-relaxed">
          캔버스에서 <strong>방, 문, 창문, 가구</strong>를 선택하면<br/>여기서 정확한 치수(cm)와 방향을 조절할 수 있습니다.
        </p>
      </div>

      <!-- 선택 상태 편집 폼 -->
      <div id="propEditor" class="space-y-3 hidden">
        <div>
          <label class="block text-[11px] font-semibold text-slate-500 mb-1">이름</label>
          <input id="propName" type="text" class="w-full px-2.5 py-1.5 text-xs bg-white border border-slate-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500" />
        </div>

        <div class="grid grid-cols-2 gap-2">
          <div>
            <label id="propWLabel" class="block text-[11px] font-semibold text-slate-500 mb-1">가로 너비 (cm)</label>
            <input id="propW" type="number" min="20" max="1200" step="5" class="w-full px-2.5 py-1.5 text-xs font-semibold bg-white border border-slate-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500" />
          </div>
          <div>
            <label id="propHLabel" class="block text-[11px] font-semibold text-slate-500 mb-1">세로 길이 (cm)</label>
            <input id="propH" type="number" min="6" max="1200" step="2" class="w-full px-2.5 py-1.5 text-xs font-semibold bg-white border border-slate-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500" />
          </div>
        </div>

        <div class="grid grid-cols-2 gap-2">
          <div>
            <label class="block text-[11px] font-semibold text-slate-500 mb-1">X 위치 (cm)</label>
            <input id="propX" type="number" min="0" max="1200" step="10" class="w-full px-2.5 py-1.5 text-xs bg-white border border-slate-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500" />
          </div>
          <div>
            <label class="block text-[11px] font-semibold text-slate-500 mb-1">Y 위치 (cm)</label>
            <input id="propY" type="number" min="0" max="1000" step="10" class="w-full px-2.5 py-1.5 text-xs bg-white border border-slate-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500" />
          </div>
        </div>

        <!-- 회전 (가구, 문, 창문) -->
        <div id="propRotationGroup" class="space-y-1.5 pt-1">
          <div class="flex items-center justify-between">
            <label class="text-[11px] font-semibold text-slate-500">회전 각도</label>
            <span id="propAngleLabel" class="text-[11px] font-bold text-blue-600">0°</span>
          </div>
          <div class="grid grid-cols-4 gap-1">
            <button type="button" data-angle="0" class="angle-preset-btn py-1.5 text-[11px] font-semibold bg-slate-100 hover:bg-slate-200 text-slate-700 rounded-lg transition">0°</button>
            <button type="button" data-angle="90" class="angle-preset-btn py-1.5 text-[11px] font-semibold bg-slate-100 hover:bg-slate-200 text-slate-700 rounded-lg transition">90°</button>
            <button type="button" data-angle="180" class="angle-preset-btn py-1.5 text-[11px] font-semibold bg-slate-100 hover:bg-slate-200 text-slate-700 rounded-lg transition">180°</button>
            <button type="button" data-angle="270" class="angle-preset-btn py-1.5 text-[11px] font-semibold bg-slate-100 hover:bg-slate-200 text-slate-700 rounded-lg transition">270°</button>
          </div>
          <button id="rotate90Btn" type="button" class="w-full py-1.5 text-xs font-semibold bg-blue-50 hover:bg-blue-100 text-blue-700 border border-blue-200 rounded-lg transition">↻ +90° 회전 (R)</button>
        </div>

        <!-- 문 전용: 여는 방향 (좌우 반전 / 앞뒤 반전) -->
        <div id="propDoorFlipGroup" class="space-y-2 pt-2 border-t border-slate-100 hidden">
          <label class="block text-[11px] font-bold text-amber-700">🚪 문 여는 방향 조절</label>
          <div class="grid grid-cols-2 gap-1.5">
            <button id="flipXBtn" type="button" class="py-2 px-2 text-xs font-semibold rounded-lg border border-amber-300 bg-amber-50 text-amber-800 hover:bg-amber-100 transition flex flex-col items-center">
              <span>⇄ 좌우 반전</span>
              <span id="flipXStatus" class="text-[10px] font-normal text-amber-600 mt-0.5">경첩: 왼쪽</span>
            </button>
            <button id="flipYBtn" type="button" class="py-2 px-2 text-xs font-semibold rounded-lg border border-amber-300 bg-amber-50 text-amber-800 hover:bg-amber-100 transition flex flex-col items-center">
              <span>⇅ 앞뒤 반전</span>
              <span id="flipYStatus" class="text-[10px] font-normal text-amber-600 mt-0.5">방향: 안쪽(아래)</span>
            </button>
          </div>
        </div>

        <!-- 배경 색상 (방, 가구 전용) -->
        <div id="propColorGroup">
          <label class="block text-[11px] font-semibold text-slate-500 mb-1">배경 색상</label>
          <div class="flex items-center gap-2">
            <input id="propColor" type="color" class="w-9 h-8 p-0.5 border border-slate-300 rounded-lg cursor-pointer" />
            <div class="flex gap-1.5">
              <button type="button" data-swatch="#f1f5f9" class="color-swatch w-6 h-6 rounded-full bg-[#f1f5f9] border border-slate-300"></button>
              <button type="button" data-swatch="#ecfdf5" class="color-swatch w-6 h-6 rounded-full bg-[#ecfdf5] border border-slate-300"></button>
              <button type="button" data-swatch="#fef9c3" class="color-swatch w-6 h-6 rounded-full bg-[#fef9c3] border border-slate-300"></button>
              <button type="button" data-swatch="#e0f2fe" class="color-swatch w-6 h-6 rounded-full bg-[#e0f2fe] border border-slate-300"></button>
              <button type="button" data-swatch="#f3e8ff" class="color-swatch w-6 h-6 rounded-full bg-[#f3e8ff] border border-slate-300"></button>
            </div>
          </div>
        </div>

        <div class="pt-2 border-t border-slate-100 grid grid-cols-2 gap-2">
          <button id="propAddRoomBtn" type="button" class="py-2 text-xs font-semibold rounded-lg border border-emerald-200 bg-emerald-50 text-emerald-700 hover:bg-emerald-100 transition">
            + 방 추가
          </button>
          <button id="deleteBtn" type="button" class="py-2 text-xs font-semibold rounded-lg border border-rose-200 bg-rose-50 text-rose-600 hover:bg-rose-100 transition">
            삭제 (Del)
          </button>
        </div>
      </div>

      <!-- 하단 단축키 안내 -->
      <div class="mt-auto bg-slate-50 rounded-xl p-3 border border-slate-100 text-[11px] text-slate-500 space-y-1">
        <p class="font-semibold text-slate-700">💡 조작 팁</p>
        <p>• <strong>파란색 네모 핸들</strong>을 드래그해 방/가구 크기 조절</p>
        <p>• <strong>Ctrl+Z / Ctrl+Y</strong>: 실행 취소 / 다시 실행</p>
        <p>• <strong>R</strong> 키: 90° 회전 / <strong>Delete</strong>: 선택 요소 삭제</p>
        <p>• <strong>📏 줄자</strong>: 캔버스에서 드래그해 거리(cm) 측정</p>
      </div>
      </div>
    </aside>
  </div>

  <!-- 토스트 알림 -->
  <div id="toast" class="fixed bottom-5 left-1/2 -translate-x-1/2 bg-slate-900 text-white text-xs font-medium px-4 py-2.5 rounded-full shadow-lg opacity-0 pointer-events-none transition-opacity duration-200 z-50"></div>

  <!-- 확인 모달 (alert/confirm 대체) -->
  <div id="confirmModal" class="fixed inset-0 bg-slate-900/40 backdrop-blur-[1px] flex items-center justify-center p-4 z-50 hidden">
    <div class="bg-white rounded-2xl shadow-2xl max-w-xs w-full p-5 space-y-4">
      <h3 id="confirmTitle" class="text-sm font-bold text-slate-800">확인</h3>
      <p id="confirmMessage" class="text-xs text-slate-600 leading-relaxed"></p>
      <div class="flex justify-end gap-2">
        <button id="confirmCancelBtn" class="px-3 py-1.5 text-xs font-medium rounded-lg border border-slate-200 text-slate-600 hover:bg-slate-50">취소</button>
        <button id="confirmOkBtn" class="px-3 py-1.5 text-xs font-semibold rounded-lg bg-rose-600 text-white hover:bg-rose-700">확인</button>
      </div>
    </div>
  </div>

  <script>
    // =========================================================================
    // 1. 상수 및 기본 평면도 데이터 (1px = 1cm)
    // =========================================================================
    const STORAGE_KEY = 'kr_floor_planner_v3';
    const CANVAS_W = 1200;
    const CANVAS_H = 850;

    // 네이버페이 부동산 3D 치수 기반 기본 방 배치 (겹치지 않게 깔끔히 배치)
    const DEFAULT_ROOMS = [
      { id: 'room-kitchen', name: '주방/다용도 (왼쪽 상단)', x: 80,  y: 80,  w: 260, h: 240, color: '#fef9c3' },
      { id: 'room-main',    name: '안방 (중앙 상단)',        x: 340, y: 80,  w: 330, h: 300, color: '#f1f5f9' },
      { id: 'room-top-r',   name: '오른쪽 상단 방',          x: 670, y: 80,  w: 350, h: 300, color: '#ecfdf5' },
      { id: 'room-bath',    name: '복도/욕실/현관',          x: 340, y: 380, w: 200, h: 150, color: '#e0f2fe' },
      { id: 'room-bot-r',   name: '작은 방 (오른쪽 하단)',   x: 670, y: 380, w: 310, h: 240, color: '#f3e8ff' },
    ];

    // 문/창문 카탈로그
    const OPENING_CATALOG = [
      { kind: 'door_single',  category: 'door',   name: '외여닫이 문', w: 90,  h: 14, desc: '90° 회전 궤적 표시' },
      { kind: 'door_double',  category: 'door',   name: '양여닫이 문', w: 160, h: 14, desc: '양쪽 대칭 궤적 표시' },
      { kind: 'door_sliding', category: 'door',   name: '미닫이 문',   w: 150, h: 14, desc: '레일 겹침 구조' },
      { kind: 'window',       category: 'window', name: '창문',        w: 120, h: 14, desc: '이중선 유리 프레임' },
      { kind: 'window_large', category: 'window', name: '큰 창 / 베란다 창', w: 200, h: 14, desc: '거실·베란다용' },
      { kind: 'outlet',       category: 'fixture', name: '콘센트 (2구)', w: 24, h: 24, desc: '전원 위치 표시' },
      { kind: 'lan_tv',       category: 'fixture', name: '인터넷 / TV 단자', w: 24, h: 24, desc: '통신 단자 위치' },
      { kind: 'switch',       category: 'fixture', name: '전등 스위치', w: 24, h: 24, desc: '스위치 위치 표시' },
      { kind: 'boiler',       category: 'fixture', name: '보일러 조절기', w: 24, h: 24, desc: '난방 컨트롤러' },
    ];

    // 가구 카탈로그
    const FURNITURE_CATALOG = [
      { name: '퀸 침대', w: 150, h: 200, color: '#bfdbfe' },
      { name: '킹 침대', w: 160, h: 200, color: '#93c5fd' },
      { name: '싱글 침대', w: 100, h: 200, color: '#dbeafe' },
      { name: '3인용 소파', w: 210, h: 90, color: '#a7f3d0' },
      { name: '책상', w: 140, h: 70, color: '#ddd6fe' },
      { name: '옷장', w: 120, h: 60, color: '#fde68a' },
      { name: '서랍장', w: 80, h: 45, color: '#fef08a' },
      { name: '식탁', w: 140, h: 80, color: '#fed7aa' },
      { name: '냉장고', w: 90, h: 70, color: '#bae6fd' },
      { name: '세탁기', w: 70, h: 70, color: '#e0e7ff' },
      { name: 'TV장', w: 180, h: 40, color: '#cbd5e1' },
    ];

    // =========================================================================
    // 2. 상태 관리
    // =========================================================================
    let state = {
      rooms: [],
      openings: [], // 문 / 창문 / 설비
      furniture: [],
      customCatalog: [], // 사용자가 직접 추가한 가구 종류
      selected: null, // { type: 'room' | 'opening' | 'furniture', id: string }
      zoom: 0.8,
      snapEnabled: true,
      lockedStructure: false, // 방 / 문 / 창문 위치 잠금
      rulerMode: false,       // 줄자 측정 모드
      activeVariant: 'A',     // 'A' | 'B'
      variants: { A: null, B: null },
    };

    let historyStack = [];
    let redoStack = [];
    let rulerMeasure = null; // { x1, y1, x2, y2 }
    let isMeasuring = false;

    let interaction = null;
    let confirmCallback = null;

    // DOM 참조
    const canvasBoard = document.getElementById('canvasBoard');
    const roomsLayer = document.getElementById('roomsLayer');
    const openingsLayer = document.getElementById('openingsLayer');
    const furnitureLayer = document.getElementById('furnitureLayer');
    const rulerOverlay = document.getElementById('rulerOverlay');
    const roomsListContainer = document.getElementById('roomsListContainer');
    const roomCountBadge = document.getElementById('roomCountBadge');
    const doorsCatalogContainer = document.getElementById('doorsCatalogContainer');
    const windowsCatalogContainer = document.getElementById('windowsCatalogContainer');
    const fixturesCatalogContainer = document.getElementById('fixturesCatalogContainer');
    const catalogContainer = document.getElementById('catalogContainer');
    const panelOpenings = document.getElementById('panelOpenings');
    const panelRooms = document.getElementById('panelRooms');
    const panelFurniture = document.getElementById('panelFurniture');
    const tabRoomsBtn = document.getElementById('tabRoomsBtn');
    const tabOpeningsBtn = document.getElementById('tabOpeningsBtn');
    const tabFurnitureBtn = document.getElementById('tabFurnitureBtn');
    const toggleSnapBtn = document.getElementById('toggleSnapBtn');
    const toggleLockBtn = document.getElementById('toggleLockBtn');
    const toggleRulerBtn = document.getElementById('toggleRulerBtn');
    const undoBtn = document.getElementById('undoBtn');
    const redoBtn = document.getElementById('redoBtn');
    const variantABtn = document.getElementById('variantABtn');
    const variantBBtn = document.getElementById('variantBBtn');
    const copyVariantBtn = document.getElementById('copyVariantBtn');
    const zoomLabel = document.getElementById('zoomLabel');
    const emptyPropState = document.getElementById('emptyPropState');
    const propEditor = document.getElementById('propEditor');
    const selectionTypeBadge = document.getElementById('selectionTypeBadge');
    const propName = document.getElementById('propName');
    const propW = document.getElementById('propW');
    const propH = document.getElementById('propH');
    const propWLabel = document.getElementById('propWLabel');
    const propHLabel = document.getElementById('propHLabel');
    const propX = document.getElementById('propX');
    const propY = document.getElementById('propY');
    const propRotationGroup = document.getElementById('propRotationGroup');
    const propAngleLabel = document.getElementById('propAngleLabel');
    const propDoorFlipGroup = document.getElementById('propDoorFlipGroup');
    const flipXStatus = document.getElementById('flipXStatus');
    const flipYStatus = document.getElementById('flipYStatus');
    const propColorGroup = document.getElementById('propColorGroup');
    const propColor = document.getElementById('propColor');
    const toastEl = document.getElementById('toast');
    const confirmModal = document.getElementById('confirmModal');
    const confirmTitle = document.getElementById('confirmTitle');
    const confirmMessage = document.getElementById('confirmMessage');

    let toastTimer = null;

    function genId(prefix) {
      return `${prefix}-${Date.now()}-${Math.random().toString(36).slice(2, 7)}`;
    }

    function snap(val) {
      if (!state.snapEnabled) return Math.round(val);
      return Math.round(val / 10) * 10;
    }

    function showToast(msg) {
      if (!toastEl) return;
      toastEl.textContent = msg;
      toastEl.classList.remove('opacity-0');
      toastEl.classList.add('opacity-100');
      if (toastTimer) clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        toastEl.classList.remove('opacity-100');
        toastEl.classList.add('opacity-0');
      }, 2200);
    }

    function openConfirm(title, message, onOk) {
      confirmTitle.textContent = title;
      confirmMessage.textContent = message;
      confirmCallback = onOk;
      confirmModal.classList.remove('hidden');
    }

    function closeConfirm() {
      confirmModal.classList.add('hidden');
      confirmCallback = null;
    }

    function snapshotCurrent() {
      return {
        rooms: JSON.parse(JSON.stringify(state.rooms)),
        openings: JSON.parse(JSON.stringify(state.openings)),
        furniture: JSON.parse(JSON.stringify(state.furniture)),
      };
    }

    function pushHistory() {
      historyStack.push(snapshotCurrent());
      if (historyStack.length > 40) historyStack.shift();
      redoStack = [];
      updateHistoryButtons();
    }

    function updateHistoryButtons() {
      if (undoBtn) undoBtn.disabled = historyStack.length === 0;
      if (redoBtn) redoBtn.disabled = redoStack.length === 0;
    }

    function undo() {
      if (historyStack.length === 0) return;
      redoStack.push(snapshotCurrent());
      const prev = historyStack.pop();
      state.rooms = prev.rooms;
      state.openings = prev.openings;
      state.furniture = prev.furniture;
      state.selected = null;
      updateHistoryButtons();
      saveState();
      renderAll();
      showToast('실행 취소됨');
    }

    function redo() {
      if (redoStack.length === 0) return;
      historyStack.push(snapshotCurrent());
      const next = redoStack.pop();
      state.rooms = next.rooms;
      state.openings = next.openings;
      state.furniture = next.furniture;
      state.selected = null;
      updateHistoryButtons();
      saveState();
      renderAll();
      showToast('다시 실행됨');
    }

    function updateVariantUI() {
      if (!variantABtn || !variantBBtn) return;
      if (state.activeVariant === 'A') {
        variantABtn.className = 'px-2 py-1 text-[11px] font-bold rounded-md bg-white text-blue-700 shadow-sm transition';
        variantBBtn.className = 'px-2 py-1 text-[11px] font-bold rounded-md text-slate-500 hover:text-slate-700 transition';
      } else {
        variantBBtn.className = 'px-2 py-1 text-[11px] font-bold rounded-md bg-white text-blue-700 shadow-sm transition';
        variantABtn.className = 'px-2 py-1 text-[11px] font-bold rounded-md text-slate-500 hover:text-slate-700 transition';
      }
    }

    function switchVariant(target) {
      if (state.activeVariant === target) return;
      state.variants[state.activeVariant] = snapshotCurrent();
      state.activeVariant = target;
      const loaded = state.variants[target] || snapshotCurrent();
      state.rooms = JSON.parse(JSON.stringify(loaded.rooms));
      state.openings = JSON.parse(JSON.stringify(loaded.openings));
      state.furniture = JSON.parse(JSON.stringify(loaded.furniture));
      state.selected = null;
      historyStack = [];
      redoStack = [];
      updateHistoryButtons();
      updateVariantUI();
      saveState();
      renderAll();
      showToast(`${target}안으로 전환되었습니다.`);
    }

    function renderRuler() {
      if (!rulerOverlay) return;
      if (!rulerMeasure) {
        rulerOverlay.innerHTML = '';
        return;
      }
      const { x1, y1, x2, y2 } = rulerMeasure;
      const dist = Math.round(Math.hypot(x2 - x1, y2 - y1));
      const mx = (x1 + x2) / 2;
      const my = (y1 + y2) / 2;
      rulerOverlay.innerHTML = `
        <line x1="${x1}" y1="${y1}" x2="${x2}" y2="${y2}" stroke="#ef4444" stroke-width="2.5" stroke-dasharray="6,4" />
        <circle cx="${x1}" cy="${y1}" r="5" fill="#ef4444" stroke="#ffffff" stroke-width="2" />
        <circle cx="${x2}" cy="${y2}" r="5" fill="#ef4444" stroke="#ffffff" stroke-width="2" />
        <rect x="${mx - 36}" y="${my - 22}" width="72" height="22" rx="6" fill="#1e293b" />
        <text x="${mx}" y="${my - 7}" fill="#ffffff" font-size="11" font-weight="bold" text-anchor="middle">${dist} cm</text>
      `;
    }

    function saveState(showNotify = false) {
      try {
        state.variants[state.activeVariant] = snapshotCurrent();
        localStorage.setItem(STORAGE_KEY, JSON.stringify({
          rooms: state.rooms,
          openings: state.openings,
          furniture: state.furniture,
          customCatalog: state.customCatalog,
          activeVariant: state.activeVariant,
          variants: state.variants,
          savedAt: new Date().toISOString(),
        }));
        const now = new Date();
        const hh = String(now.getHours()).padStart(2, '0');
        const mm = String(now.getMinutes()).padStart(2, '0');
        const ss = String(now.getSeconds()).padStart(2, '0');
        const statusEl = document.getElementById('autoSaveStatus');
        if (statusEl) {
          statusEl.textContent = `자동 저장됨 (${hh}:${mm}:${ss})`;
        }
        if (showNotify) {
          showToast('현재 배치 상태가 브라우저에 저장되었습니다.');
        }
      } catch (e) {
        console.error('저장 실패:', e);
        if (showNotify) showToast('저장에 실패했습니다. 용량을 확인해 주세요.');
      }
    }

    function exportToJSON() {
      try {
        const payload = {
          version: 3,
          exportedAt: new Date().toISOString(),
          rooms: state.rooms,
          openings: state.openings,
          furniture: state.furniture,
          customCatalog: state.customCatalog,
        };
        const blob = new Blob([JSON.stringify(payload, null, 2)], { type: 'application/json' });
        const url = URL.createObjectURL(blob);
        const link = document.createElement('a');
        link.href = url;
        link.download = `floor_plan_${new Date().toISOString().slice(0, 10)}.json`;
        link.click();
        URL.revokeObjectURL(url);
        showToast('JSON 백업 파일이 다운로드되었습니다.');
      } catch (e) {
        console.error('JSON 백업 실패:', e);
        showToast('JSON 파일 저장에 실패했습니다.');
      }
    }

    function importFromJSON(file) {
      if (!file) return;
      const reader = new FileReader();
      reader.onload = (ev) => {
        try {
          const parsed = JSON.parse(ev.target.result);
          if (!Array.isArray(parsed.rooms) || !Array.isArray(parsed.furniture)) {
            showToast('올바른 평면도 JSON 파일이 아닙니다.');
            return;
          }
          state.rooms = parsed.rooms;
          state.openings = Array.isArray(parsed.openings) ? parsed.openings : [];
          state.furniture = parsed.furniture;
          state.customCatalog = Array.isArray(parsed.customCatalog) ? parsed.customCatalog : [];
          state.selected = null;
          saveState();
          renderCatalog();
          renderAll();
          showToast('JSON 파일에서 배치 상태를 불러왔습니다.');
        } catch (err) {
          console.error('JSON 불러오기 실패:', err);
          showToast('JSON 파일을 읽는 중 오류가 발생했습니다.');
        }
      };
      reader.readAsText(file);
    }

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (raw) {
          const parsed = JSON.parse(raw);
          if (Array.isArray(parsed.rooms) && Array.isArray(parsed.furniture)) {
            state.rooms = parsed.rooms;
            state.openings = Array.isArray(parsed.openings) ? parsed.openings : [];
            state.furniture = parsed.furniture;
            state.customCatalog = Array.isArray(parsed.customCatalog) ? parsed.customCatalog : [];
            state.activeVariant = parsed.activeVariant === 'B' ? 'B' : 'A';
            state.variants = parsed.variants || { A: snapshotCurrent(), B: null };
            return;
          }
        }
      } catch (e) {
        console.error('불러오기 실패:', e);
      }
      state.rooms = JSON.parse(JSON.stringify(DEFAULT_ROOMS));
      state.openings = [];
      state.furniture = [];
      state.variants = { A: snapshotCurrent(), B: null };
    }

    function getListByType(type) {
      if (type === 'room') return state.rooms;
      if (type === 'opening') return state.openings;
      return state.furniture;
    }

    function getSelectedObject() {
      if (!state.selected) return null;
      return getListByType(state.selected.type).find(item => item.id === state.selected.id) || null;
    }

    function applyZoom() {
      canvasBoard.style.transform = `scale(${state.zoom})`;
      zoomLabel.textContent = `${Math.round(state.zoom * 100)}%`;
    }

    // =========================================================================
    // 4. 문 / 창문 SVG 렌더링 헬퍼 (건축 기호: 90° 회전 궤적, 반전 지원)
    // =========================================================================
    function buildOpeningSVG(op, isSel) {
      const w = op.w;
      const h = op.h; // 벽 두께 (기본 14cm)
      const stroke = isSel ? '#2563eb' : '#92400e';
      const arcStroke = isSel ? '#2563eb' : '#d97706';
      const arcFill = isSel ? 'rgba(37, 99, 235, 0.12)' : 'rgba(217, 119, 6, 0.10)';
      const winStroke = isSel ? '#2563eb' : '#0284c7';

      const sx = op.flipX ? -1 : 1;
      const sy = op.flipY ? -1 : 1;

      if (op.kind === 'door_single') {
        // 외여닫이 문: 벽(0..h) 바깥쪽으로 w만큼의 반경으로 90° 열리는 궤적
        const svgH = h + w;
        return `
          <svg width="${w}" height="${svgH}" viewBox="0 0 ${w} ${svgH}" class="overflow-visible pointer-events-none"
               style="position:absolute; left:0; top:0; transform-origin: ${w/2}px ${h/2}px; transform: scale(${sx}, ${sy});">
            <!-- 벽 개구부 베이스 -->
            <rect x="0" y="0" width="${w}" height="${h}" fill="#ffffff" stroke="${stroke}" stroke-width="2" />
            <!-- 열리는 영역(부채꼴 궤적) -->
            <path d="M 0 ${h} L 0 ${h + w} A ${w} ${w} 0 0 0 ${w} ${h} Z"
                  fill="${arcFill}" stroke="${arcStroke}" stroke-width="1.5" stroke-dasharray="5,4" />
            <!-- 열린 문짝 (경첩: 0, h) -->
            <rect x="0" y="${h}" width="5" height="${w}" fill="${stroke}" rx="1" />
            <!-- 경첩 표시 -->
            <circle cx="2" cy="${h}" r="3.5" fill="${stroke}" />
          </svg>
        `;
      }

      if (op.kind === 'door_double') {
        // 양여닫이 문: 좌/우 각각 w/2 반경으로 대칭으로 열림
        const half = w / 2;
        const svgH = h + half;
        return `
          <svg width="${w}" height="${svgH}" viewBox="0 0 ${w} ${svgH}" class="overflow-visible pointer-events-none"
               style="position:absolute; left:0; top:0; transform-origin: ${w/2}px ${h/2}px; transform: scale(${sx}, ${sy});">
            <rect x="0" y="0" width="${w}" height="${h}" fill="#ffffff" stroke="${stroke}" stroke-width="2" />
            <!-- 왼쪽 궤적 -->
            <path d="M 0 ${h} L 0 ${h + half} A ${half} ${half} 0 0 0 ${half} ${h} Z"
                  fill="${arcFill}" stroke="${arcStroke}" stroke-width="1.5" stroke-dasharray="5,4" />
            <!-- 오른쪽 궤적 -->
            <path d="M ${w} ${h} L ${w} ${h + half} A ${half} ${half} 0 0 1 ${half} ${h} Z"
                  fill="${arcFill}" stroke="${arcStroke}" stroke-width="1.5" stroke-dasharray="5,4" />
            <!-- 양쪽 문짝 -->
            <rect x="0" y="${h}" width="4.5" height="${half}" fill="${stroke}" rx="1" />
            <rect x="${w - 4.5}" y="${h}" width="4.5" height="${half}" fill="${stroke}" rx="1" />
          </svg>
        `;
      }

      if (op.kind === 'door_sliding') {
        // 미닫이 문: 레일 겹침 표시
        const panelW = w * 0.56;
        return `
          <svg width="${w}" height="${h}" viewBox="0 0 ${w} ${h}" class="overflow-visible pointer-events-none"
               style="position:absolute; left:0; top:0;">
            <rect x="0" y="0" width="${w}" height="${h}" fill="#ffffff" stroke="${stroke}" stroke-width="2" />
            <rect x="2" y="2.5" width="${panelW}" height="${(h/2) - 3}" fill="#fde68a" stroke="${stroke}" stroke-width="1.5" />
            <rect x="${w - panelW - 2}" y="${(h/2) + 0.5}" width="${panelW}" height="${(h/2) - 3}" fill="#fcd34d" stroke="${stroke}" stroke-width="1.5" />
          </svg>
        `;
      }

      if (op.category === 'fixture') {
        const iconMap = {
          outlet: '⚡',
          lan_tv: '🌐',
          switch: '💡',
          boiler: '🌡️',
        };
        const bgMap = {
          outlet: '#fef08a',
          lan_tv: '#e0f2fe',
          switch: '#dcfce7',
          boiler: '#fee2e2',
        };
        const borderMap = {
          outlet: '#ca8a04',
          lan_tv: '#0284c7',
          switch: '#16a34a',
          boiler: '#dc2626',
        };
        return `
          <div class="w-full h-full flex items-center justify-center rounded-md text-xs pointer-events-none"
               style="background:${bgMap[op.kind] || '#f8fafc'}; border:2px solid ${isSel ? '#2563eb' : (borderMap[op.kind] || '#475569')};">
            ${iconMap[op.kind] || '•'}
          </div>
        `;
      }

      // 창문 / 큰 창(베란다 창): 이중선 유리 프레임
      const glassFill = isSel ? '#dbeafe' : '#e0f2fe';
      return `
        <svg width="${w}" height="${h}" viewBox="0 0 ${w} ${h}" class="overflow-visible pointer-events-none"
             style="position:absolute; left:0; top:0;">
          <rect x="0" y="0" width="${w}" height="${h}" fill="${glassFill}" stroke="${winStroke}" stroke-width="2" />
          <line x1="0" y1="${h * 0.35}" x2="${w}" y2="${h * 0.35}" stroke="${winStroke}" stroke-width="1.5" />
          <line x1="0" y1="${h * 0.65}" x2="${w}" y2="${h * 0.65}" stroke="${winStroke}" stroke-width="1.5" />
          ${op.kind === 'window_large' ? `<line x1="${w/2}" y1="0" x2="${w/2}" y2="${h}" stroke="${winStroke}" stroke-width="2" />` : ''}
        </svg>
      `;
    }

    // =========================================================================
    // 5. 렌더링
    // =========================================================================
    function renderRoomsList() {
      roomCountBadge.textContent = state.rooms.length;
      if (state.rooms.length === 0) {
        roomsListContainer.innerHTML = `<p class="text-xs text-slate-400 text-center py-4">추가된 방이 없습니다.</p>`;
        return;
      }

      roomsListContainer.innerHTML = state.rooms.map(room => {
        const isSel = state.selected && state.selected.type === 'room' && state.selected.id === room.id;
        return `
          <button
            type="button"
            data-room-id="${room.id}"
            class="room-list-item w-full flex items-center justify-between px-2.5 py-2 rounded-lg border text-left transition ${isSel ? 'border-blue-500 bg-blue-50 text-blue-800 shadow-sm' : 'border-slate-200 bg-white hover:border-slate-300 text-slate-700'}"
          >
            <div class="flex items-center gap-2 min-w-0">
              <span class="w-3.5 h-3.5 rounded border border-slate-300 shrink-0" style="background:${room.color}"></span>
              <span class="text-xs font-semibold truncate">${room.name}</span>
            </div>
            <span class="text-[10px] font-semibold px-1.5 py-0.5 rounded bg-slate-100 text-slate-600 shrink-0">${room.w}×${room.h}</span>
          </button>
        `;
      }).join('');

      roomsListContainer.querySelectorAll('.room-list-item').forEach(btn => {
        btn.addEventListener('click', () => {
          state.selected = { type: 'room', id: btn.dataset.roomId };
          renderAll();
        });
      });
    }

    function renderOpeningsCatalog() {
      const renderBtn = (item) => {
        const isDoor = item.category === 'door';
        const isFixture = item.category === 'fixture';
        const badgeCls = isDoor
          ? 'bg-amber-50 text-amber-700 border-amber-200'
          : isFixture
            ? 'bg-emerald-50 text-emerald-700 border-emerald-200'
            : 'bg-sky-50 text-sky-700 border-sky-200';
        const icon = isDoor ? '🚪' : isFixture ? (item.kind === 'outlet' ? '⚡' : item.kind === 'lan_tv' ? '🌐' : item.kind === 'switch' ? '💡' : '🌡️') : '🪟';
        return `
          <button
            type="button"
            data-op-kind="${item.kind}"
            class="opening-catalog-btn flex items-center justify-between px-2.5 py-2 rounded-lg border border-slate-200 bg-white hover:border-blue-400 hover:bg-blue-50/40 transition text-left"
          >
            <div class="flex items-center gap-2 min-w-0">
              <span class="text-sm shrink-0">${icon}</span>
              <div class="min-w-0">
                <div class="text-xs font-semibold text-slate-700 truncate">${item.name}</div>
                <div class="text-[10px] text-slate-400 truncate">${item.desc}</div>
              </div>
            </div>
            <span class="text-[10px] font-semibold px-1.5 py-0.5 rounded border shrink-0 ${badgeCls}">${item.w}cm</span>
          </button>
        `;
      };

      doorsCatalogContainer.innerHTML = OPENING_CATALOG.filter(i => i.category === 'door').map(renderBtn).join('');
      windowsCatalogContainer.innerHTML = OPENING_CATALOG.filter(i => i.category === 'window').map(renderBtn).join('');
      fixturesCatalogContainer.innerHTML = OPENING_CATALOG.filter(i => i.category === 'fixture').map(renderBtn).join('');

      panelOpenings.querySelectorAll('.opening-catalog-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          const item = OPENING_CATALOG.find(i => i.kind === btn.dataset.opKind);
          if (item) addOpening(item);
        });
      });
    }

    function renderCatalog() {
      const allItems = [
        ...state.customCatalog.map(item => ({ ...item, isCustom: true })),
        ...FURNITURE_CATALOG.map(item => ({ ...item, isCustom: false })),
      ];

      catalogContainer.innerHTML = allItems.map((item, idx) => `
        <div class="flex items-center gap-1">
          <button
            type="button"
            data-add-name="${item.name}"
            data-add-w="${item.w}"
            data-add-h="${item.h}"
            data-add-color="${item.color}"
            class="catalog-item flex-1 flex items-center justify-between px-2.5 py-2 rounded-lg border border-slate-200 bg-white hover:border-blue-400 hover:bg-blue-50/40 transition text-left min-w-0"
          >
            <div class="flex items-center gap-2 min-w-0">
              <span class="w-3.5 h-3.5 rounded border border-slate-300 shrink-0" style="background:${item.color}"></span>
              <span class="text-xs font-medium text-slate-700 truncate">${item.name}</span>
            </div>
            <span class="text-[10px] font-semibold text-slate-500 bg-slate-100 px-1.5 py-0.5 rounded shrink-0">${item.w}×${item.h}cm</span>
          </button>
          ${item.isCustom ? `
            <button type="button" data-del-custom-idx="${idx}" class="del-custom-btn px-2 py-2 text-xs text-rose-500 hover:bg-rose-50 rounded-lg border border-transparent hover:border-rose-200 transition" title="목록에서 삭제">✕</button>
          ` : ''}
        </div>
      `).join('');

      catalogContainer.querySelectorAll('.catalog-item').forEach(btn => {
        btn.addEventListener('click', () => {
          addFurniture(btn.dataset.addName, Number(btn.dataset.addW), Number(btn.dataset.addH), btn.dataset.addColor);
        });
      });

      catalogContainer.querySelectorAll('.del-custom-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          const i = Number(btn.dataset.delCustomIdx);
          state.customCatalog.splice(i, 1);
          saveState();
          renderCatalog();
          showToast('커스텀 가구 종류가 목록에서 삭제되었습니다.');
        });
      });
    }

    function renderCanvas() {
      // 1) 방 레이어
      roomsLayer.innerHTML = state.rooms.map(room => {
        const isSel = state.selected && state.selected.type === 'room' && state.selected.id === room.id;
        return `
          <div
            data-type="room"
            data-id="${room.id}"
            class="canvas-item absolute flex flex-col items-center justify-center cursor-move ${isSel ? 'ring-2 ring-blue-600 z-20 shadow-lg' : 'z-10 hover:ring-2 hover:ring-slate-400'}"
            style="
              left: ${room.x}px;
              top: ${room.y}px;
              width: ${room.w}px;
              height: ${room.h}px;
              background-color: ${room.color};
              border: 3px solid ${isSel ? '#2563eb' : '#334155'};
            "
          >
            <div class="pointer-events-none text-center px-2">
              <div class="text-xs font-bold text-slate-800 leading-tight">${room.name}</div>
              <div class="dim-label text-[11px] font-semibold text-slate-600 mt-0.5">${room.w}cm × ${room.h}cm</div>
            </div>
            ${isSel ? `
              <div class="resize-handle handle-e" data-handle="e" title="가로 크기 조절"></div>
              <div class="resize-handle handle-s" data-handle="s" title="세로 크기 조절"></div>
              <div class="resize-handle handle-se" data-handle="se" title="가로/세로 동시 조절"></div>
            ` : ''}
          </div>
        `;
      }).join('');

      // 2) 문 / 창문 레이어
      openingsLayer.innerHTML = state.openings.map(op => {
        const isSel = state.selected && state.selected.type === 'opening' && state.selected.id === op.id;
        const angle = op.angle || 0;
        return `
          <div
            data-type="opening"
            data-id="${op.id}"
            class="canvas-item absolute cursor-move ${isSel ? 'z-40' : 'z-20'}"
            style="
              left: ${op.x}px;
              top: ${op.y}px;
              width: ${op.w}px;
              height: ${op.h}px;
              transform: rotate(${angle}deg);
              transform-origin: center center;
              ${isSel ? 'box-shadow: 0 0 0 2px #2563eb; border-radius: 2px;' : ''}
            "
            title="${op.name} (${op.w}cm)"
          >
            ${buildOpeningSVG(op, isSel)}
            <div class="pointer-events-none absolute -top-4 left-1/2 -translate-x-1/2 whitespace-nowrap text-[9px] font-bold px-1 rounded ${isSel ? 'bg-blue-600 text-white' : 'bg-white/85 text-slate-600 border border-slate-200'}">
              ${op.name} ${op.w}cm
            </div>
          </div>
        `;
      }).join('');

      // 3) 가구 레이어
      furnitureLayer.innerHTML = state.furniture.map(f => {
        const isSel = state.selected && state.selected.type === 'furniture' && state.selected.id === f.id;
        const angle = f.angle || 0;
        return `
          <div
            data-type="furniture"
            data-id="${f.id}"
            class="canvas-item absolute flex flex-col items-center justify-center rounded-md cursor-move shadow-sm ${isSel ? 'ring-2 ring-blue-600 z-40 shadow-lg' : 'z-30 hover:ring-2 hover:ring-blue-400'}"
            style="
              left: ${f.x}px;
              top: ${f.y}px;
              width: ${f.w}px;
              height: ${f.h}px;
              background-color: ${f.color};
              border: 2px solid ${isSel ? '#2563eb' : 'rgba(30, 41, 59, 0.45)'};
              transform: rotate(${angle}deg);
              transform-origin: center center;
            "
          >
            <div class="pointer-events-none text-center px-1 leading-tight overflow-hidden max-w-full">
              <div class="text-[11px] font-bold text-slate-800 truncate">${f.name}</div>
              <div class="dim-label text-[9px] font-semibold text-slate-600">${f.w}×${f.h}</div>
            </div>
            ${isSel ? `
              <div class="resize-handle handle-e" data-handle="e" title="가로 조절"></div>
              <div class="resize-handle handle-s" data-handle="s" title="세로 조절"></div>
              <div class="resize-handle handle-se" data-handle="se" title="크기 조절"></div>
            ` : ''}
          </div>
        `;
      }).join('');
    }

    function renderProperties() {
      const obj = getSelectedObject();
      if (!obj) {
        emptyPropState.classList.remove('hidden');
        propEditor.classList.add('hidden');
        selectionTypeBadge.textContent = '없음';
        selectionTypeBadge.className = 'text-[10px] font-semibold px-2 py-0.5 rounded-full bg-slate-100 text-slate-500';
        return;
      }

      emptyPropState.classList.add('hidden');
      propEditor.classList.remove('hidden');

      const type = state.selected.type;
      const isRoom = type === 'room';
      const isOpening = type === 'opening';
      const isDoorSwing = isOpening && (obj.kind === 'door_single' || obj.kind === 'door_double');

      if (isRoom) {
        selectionTypeBadge.textContent = '방';
        selectionTypeBadge.className = 'text-[10px] font-semibold px-2 py-0.5 rounded-full bg-emerald-100 text-emerald-700';
        propWLabel.textContent = '가로 너비 (cm)';
        propHLabel.textContent = '세로 길이 (cm)';
      } else if (isOpening) {
        const isDoor = obj.category === 'door';
        selectionTypeBadge.textContent = isDoor ? '문' : '창문';
        selectionTypeBadge.className = isDoor
          ? 'text-[10px] font-semibold px-2 py-0.5 rounded-full bg-amber-100 text-amber-700'
          : 'text-[10px] font-semibold px-2 py-0.5 rounded-full bg-sky-100 text-sky-700';
        propWLabel.textContent = '폭 (cm)';
        propHLabel.textContent = '벽 두께 (cm)';
      } else {
        selectionTypeBadge.textContent = '가구';
        selectionTypeBadge.className = 'text-[10px] font-semibold px-2 py-0.5 rounded-full bg-blue-100 text-blue-700';
        propWLabel.textContent = '가로 너비 (cm)';
        propHLabel.textContent = '세로 길이 (cm)';
      }

      if (document.activeElement !== propName) propName.value = obj.name;
      if (document.activeElement !== propW) propW.value = obj.w;
      if (document.activeElement !== propH) propH.value = obj.h;
      if (document.activeElement !== propX) propX.value = obj.x;
      if (document.activeElement !== propY) propY.value = obj.y;

      // 회전
      if (!isRoom) {
        propRotationGroup.classList.remove('hidden');
        propAngleLabel.textContent = `${obj.angle || 0}°`;
      } else {
        propRotationGroup.classList.add('hidden');
      }

      // 문 여는 방향 (좌우 반전 / 앞뒤 반전)
      if (isDoorSwing) {
        propDoorFlipGroup.classList.remove('hidden');
        flipXStatus.textContent = obj.flipX ? '경첩: 오른쪽' : '경첩: 왼쪽';
        flipYStatus.textContent = obj.flipY ? '방향: 바깥쪽(위)' : '방향: 안쪽(아래)';
      } else {
        propDoorFlipGroup.classList.add('hidden');
      }

      // 색상 (문/창문 제외)
      if (!isOpening) {
        propColorGroup.classList.remove('hidden');
        propColor.value = obj.color || '#f1f5f9';
      } else {
        propColorGroup.classList.add('hidden');
      }
    }

    function renderAll() {
      renderRoomsList();
      renderCanvas();
      renderProperties();
    }

    // =========================================================================
    // 6. 액션 (추가 / 삭제)
    // =========================================================================
    function addRoom() {
      pushHistory();
      const idx = state.rooms.length + 1;
      const newRoom = {
        id: genId('room'),
        name: `새 방 ${idx}`,
        x: snap(120 + (idx % 4) * 30),
        y: snap(460 + (idx % 3) * 30),
        w: 260,
        h: 220,
        color: '#f8fafc',
      };
      state.rooms.push(newRoom);
      state.selected = { type: 'room', id: newRoom.id };
      saveState();
      renderAll();
      showToast(`'${newRoom.name}' 추가됨`);
    }

    function addOpening(item) {
      pushHistory();
      const sel = getSelectedObject();
      let startX = 460;
      let startY = 373;
      if (sel && state.selected.type === 'room') {
        startX = sel.x + Math.max(0, (sel.w - item.w) / 2);
        startY = sel.y + sel.h - item.h / 2;
      }

      const newOp = {
        id: genId('op'),
        kind: item.kind,
        category: item.category,
        name: item.name,
        w: item.w,
        h: item.h,
        x: snap(startX),
        y: snap(startY),
        angle: 0,
        flipX: false,
        flipY: false,
      };
      state.openings.push(newOp);
      state.selected = { type: 'opening', id: newOp.id };
      saveState();
      renderAll();
      showToast(`'${item.name}' 추가됨`);
    }

    function addFurniture(name, w, h, color) {
      pushHistory();
      const sel = getSelectedObject();
      let startX = 480;
      let startY = 220;
      if (sel && state.selected.type === 'room') {
        startX = sel.x + Math.max(0, (sel.w - w) / 2);
        startY = sel.y + Math.max(0, (sel.h - h) / 2);
      }

      const newFurn = {
        id: genId('furn'),
        name,
        w,
        h,
        color,
        x: snap(startX),
        y: snap(startY),
        angle: 0,
      };
      state.furniture.push(newFurn);
      state.selected = { type: 'furniture', id: newFurn.id };
      saveState();
      renderAll();
      showToast(`'${name}' 추가됨`);
    }

    function deleteSelected() {
      if (!state.selected) return;
      pushHistory();
      const t = state.selected.type;
      if (t === 'room') {
        state.rooms = state.rooms.filter(r => r.id !== state.selected.id);
      } else if (t === 'opening') {
        state.openings = state.openings.filter(o => o.id !== state.selected.id);
      } else {
        state.furniture = state.furniture.filter(f => f.id !== state.selected.id);
      }
      state.selected = null;
      saveState();
      renderAll();
      showToast('삭제되었습니다.');
    }

    // =========================================================================
    // 7. Pointer Events 드래그 & 리사이즈 (+ 줄자 / 잠금)
    // =========================================================================
    canvasBoard.addEventListener('pointerdown', (e) => {
      if (state.rulerMode) {
        const rect = canvasBoard.getBoundingClientRect();
        const x = (e.clientX - rect.left) / state.zoom;
        const y = (e.clientY - rect.top) / state.zoom;
        isMeasuring = true;
        rulerMeasure = { x1: snap(x), y1: snap(y), x2: snap(x), y2: snap(y) };
        renderRuler();
        canvasBoard.setPointerCapture(e.pointerId);
        return;
      }

      const handleEl = e.target.closest('.resize-handle');
      const itemEl = e.target.closest('.canvas-item');

      if (!itemEl) {
        state.selected = null;
        renderAll();
        return;
      }

      e.stopPropagation();
      const type = itemEl.dataset.type;
      const id = itemEl.dataset.id;

      // 구조 잠금이 켜져 있으면 방/문/창문 드래그 방지
      if (state.lockedStructure && (type === 'room' || type === 'opening')) {
        state.selected = { type, id };
        renderAll();
        showToast('잠금 상태입니다. 이동하려면 상단 🔓 잠금을 해제하세요.');
        return;
      }

      state.selected = { type, id };
      const obj = getSelectedObject();
      if (!obj) return;

      pushHistory();
      interaction = {
        mode: handleEl ? 'resize' : 'move',
        handle: handleEl ? handleEl.dataset.handle : null,
        type,
        id,
        startClientX: e.clientX,
        startClientY: e.clientY,
        origX: obj.x,
        origY: obj.y,
        origW: obj.w,
        origH: obj.h,
        moved: false,
      };

      canvasBoard.setPointerCapture(e.pointerId);
      renderAll();
    });

    canvasBoard.addEventListener('pointermove', (e) => {
      if (isMeasuring && rulerMeasure) {
        const rect = canvasBoard.getBoundingClientRect();
        const x = (e.clientX - rect.left) / state.zoom;
        const y = (e.clientY - rect.top) / state.zoom;
        rulerMeasure.x2 = snap(x);
        rulerMeasure.y2 = snap(y);
        renderRuler();
        return;
      }

      if (!interaction) return;

      const dx = (e.clientX - interaction.startClientX) / state.zoom;
      const dy = (e.clientY - interaction.startClientY) / state.zoom;
      const obj = getListByType(interaction.type).find(item => item.id === interaction.id);
      if (!obj) return;

      if (Math.abs(dx) > 2 || Math.abs(dy) > 2) interaction.moved = true;

      if (interaction.mode === 'move') {
        obj.x = Math.max(0, Math.min(CANVAS_W - obj.w, snap(interaction.origX + dx)));
        obj.y = Math.max(0, Math.min(CANVAS_H - obj.h, snap(interaction.origY + dy)));
      } else if (interaction.mode === 'resize') {
        const minH = interaction.type === 'opening' ? 6 : 20;
        if (interaction.handle === 'e' || interaction.handle === 'se') {
          obj.w = Math.max(20, Math.min(CANVAS_W - obj.x, snap(interaction.origW + dx)));
        }
        if (interaction.handle === 's' || interaction.handle === 'se') {
          obj.h = Math.max(minH, Math.min(CANVAS_H - obj.y, snap(interaction.origH + dy)));
        }
      }

      renderCanvas();
      renderProperties();
    });

    function endInteraction(e) {
      if (isMeasuring) {
        isMeasuring = false;
        try { canvasBoard.releasePointerCapture(e.pointerId); } catch (_) {}
        return;
      }
      if (!interaction) return;
      if (interaction.moved) {
        saveState();
        renderRoomsList();
      } else {
        historyStack.pop();
        updateHistoryButtons();
      }
      interaction = null;
      try {
        canvasBoard.releasePointerCapture(e.pointerId);
      } catch (_) {}
    }

    canvasBoard.addEventListener('pointerup', endInteraction);
    canvasBoard.addEventListener('pointercancel', endInteraction);

    // =========================================================================
    // 8. PNG 저장 (방 + 문/창문 + 가구 전체 출력)
    // =========================================================================
    function exportToPNG() {
      const exportCanvas = document.createElement('canvas');
      exportCanvas.width = CANVAS_W;
      exportCanvas.height = CANVAS_H;
      const ctx = exportCanvas.getContext('2d');

      ctx.fillStyle = '#ffffff';
      ctx.fillRect(0, 0, CANVAS_W, CANVAS_H);

      // 그리드
      ctx.strokeStyle = 'rgba(59, 130, 246, 0.16)';
      ctx.lineWidth = 1;
      for (let x = 0; x <= CANVAS_W; x += 100) {
        ctx.beginPath(); ctx.moveTo(x, 0); ctx.lineTo(x, CANVAS_H); ctx.stroke();
      }
      for (let y = 0; y <= CANVAS_H; y += 100) {
        ctx.beginPath(); ctx.moveTo(0, y); ctx.lineTo(CANVAS_W, y); ctx.stroke();
      }

      // 1) 방
      state.rooms.forEach(room => {
        ctx.fillStyle = room.color;
        ctx.fillRect(room.x, room.y, room.w, room.h);
        ctx.strokeStyle = '#334155';
        ctx.lineWidth = 3;
        ctx.strokeRect(room.x, room.y, room.w, room.h);

        ctx.fillStyle = '#1e293b';
        ctx.font = 'bold 13px sans-serif';
        ctx.textAlign = 'center';
        ctx.textBaseline = 'middle';
        ctx.fillText(room.name, room.x + room.w / 2, room.y + room.h / 2 - 8);
        ctx.fillStyle = '#475569';
        ctx.font = '600 11px sans-serif';
        ctx.fillText(`${room.w}cm × ${room.h}cm`, room.x + room.w / 2, room.y + room.h / 2 + 10);
      });

      // 2) 문 / 창문
      state.openings.forEach(op => {
        ctx.save();
        ctx.translate(op.x + op.w / 2, op.y + op.h / 2);
        ctx.rotate(((op.angle || 0) * Math.PI) / 180);
        if (op.category === 'door' && op.kind !== 'door_sliding') {
          ctx.scale(op.flipX ? -1 : 1, op.flipY ? -1 : 1);
        }

        const hw = op.w / 2;
        const hh = op.h / 2;

        if (op.kind === 'door_single') {
          ctx.fillStyle = '#ffffff';
          ctx.fillRect(-hw, -hh, op.w, op.h);
          ctx.strokeStyle = '#92400e';
          ctx.lineWidth = 2;
          ctx.strokeRect(-hw, -hh, op.w, op.h);

          ctx.beginPath();
          ctx.moveTo(-hw, hh);
          ctx.arc(-hw, hh, op.w, Math.PI / 2, 0, true);
          ctx.closePath();
          ctx.fillStyle = 'rgba(217, 119, 6, 0.12)';
          ctx.fill();
          ctx.setLineDash([5, 4]);
          ctx.strokeStyle = '#d97706';
          ctx.lineWidth = 1.5;
          ctx.stroke();
          ctx.setLineDash([]);

          ctx.fillStyle = '#92400e';
          ctx.fillRect(-hw, hh, 5, op.w);
        } else if (op.kind === 'door_double') {
          const half = op.w / 2;
          ctx.fillStyle = '#ffffff';
          ctx.fillRect(-hw, -hh, op.w, op.h);
          ctx.strokeStyle = '#92400e';
          ctx.lineWidth = 2;
          ctx.strokeRect(-hw, -hh, op.w, op.h);

          ctx.fillStyle = 'rgba(217, 119, 6, 0.12)';
          ctx.strokeStyle = '#d97706';
          ctx.lineWidth = 1.5;
          ctx.setLineDash([5, 4]);

          ctx.beginPath();
          ctx.moveTo(-hw, hh);
          ctx.arc(-hw, hh, half, Math.PI / 2, 0, true);
          ctx.closePath();
          ctx.fill(); ctx.stroke();

          ctx.beginPath();
          ctx.moveTo(hw, hh);
          ctx.arc(hw, hh, half, Math.PI / 2, Math.PI, false);
          ctx.closePath();
          ctx.fill(); ctx.stroke();
          ctx.setLineDash([]);

          ctx.fillStyle = '#92400e';
          ctx.fillRect(-hw, hh, 4.5, half);
          ctx.fillRect(hw - 4.5, hh, 4.5, half);
        } else if (op.kind === 'door_sliding') {
          ctx.fillStyle = '#ffffff';
          ctx.fillRect(-hw, -hh, op.w, op.h);
          ctx.strokeStyle = '#92400e';
          ctx.lineWidth = 2;
          ctx.strokeRect(-hw, -hh, op.w, op.h);
          ctx.fillStyle = '#fde68a';
          ctx.fillRect(-hw + 2, -hh + 2, op.w * 0.56, op.h / 2 - 2);
          ctx.fillStyle = '#fcd34d';
          ctx.fillRect(hw - op.w * 0.56 - 2, 0, op.w * 0.56, op.h / 2 - 2);
        } else {
          ctx.fillStyle = '#e0f2fe';
          ctx.fillRect(-hw, -hh, op.w, op.h);
          ctx.strokeStyle = '#0284c7';
          ctx.lineWidth = 2;
          ctx.strokeRect(-hw, -hh, op.w, op.h);
          ctx.beginPath();
          ctx.moveTo(-hw, -hh + op.h * 0.35);
          ctx.lineTo(hw, -hh + op.h * 0.35);
          ctx.moveTo(-hw, -hh + op.h * 0.65);
          ctx.lineTo(hw, -hh + op.h * 0.65);
          ctx.stroke();
        }
        ctx.restore();
      });

      // 3) 가구
      state.furniture.forEach(f => {
        ctx.save();
        ctx.translate(f.x + f.w / 2, f.y + f.h / 2);
        ctx.rotate(((f.angle || 0) * Math.PI) / 180);

        ctx.fillStyle = f.color;
        ctx.fillRect(-f.w / 2, -f.h / 2, f.w, f.h);
        ctx.strokeStyle = 'rgba(30, 41, 59, 0.5)';
        ctx.lineWidth = 2;
        ctx.strokeRect(-f.w / 2, -f.h / 2, f.w, f.h);

        ctx.fillStyle = '#1e293b';
        ctx.font = 'bold 11px sans-serif';
        ctx.textAlign = 'center';
        ctx.textBaseline = 'middle';
        ctx.fillText(f.name, 0, -6);
        ctx.fillStyle = '#475569';
        ctx.font = '600 9px sans-serif';
        ctx.fillText(`${f.w}×${f.h}`, 0, 8);
        ctx.restore();
      });

      const link = document.createElement('a');
      link.download = `새집_평면도_가구배치_${new Date().toISOString().slice(0, 10)}.png`;
      link.href = exportCanvas.toDataURL('image/png');
      link.click();
      showToast('PNG 이미지로 저장되었습니다.');
    }

    // =========================================================================
    // 9. UI 이벤트 연결
    // =========================================================================
    function switchTab(activeBtn, activePanel) {
      [tabRoomsBtn, tabOpeningsBtn, tabFurnitureBtn].forEach(b => {
        b.className = 'py-1.5 text-xs font-semibold rounded-md text-slate-500 hover:text-slate-700';
      });
      [panelRooms, panelOpenings, panelFurniture].forEach(p => p.classList.add('hidden'));
      activeBtn.className = 'py-1.5 text-xs font-semibold rounded-md bg-white text-blue-700 shadow-sm';
      activePanel.classList.remove('hidden');
    }

    tabRoomsBtn.addEventListener('click', () => switchTab(tabRoomsBtn, panelRooms));
    tabOpeningsBtn.addEventListener('click', () => switchTab(tabOpeningsBtn, panelOpenings));
    tabFurnitureBtn.addEventListener('click', () => switchTab(tabFurnitureBtn, panelFurniture));

    document.getElementById('topAddRoomBtn').addEventListener('click', addRoom);
    document.getElementById('sidebarAddRoomBtn').addEventListener('click', addRoom);
    document.getElementById('propAddRoomBtn').addEventListener('click', addRoom);

    // 모바일 사이드바 접기 / 펼치기
    const leftSidebar = document.getElementById('leftSidebar');
    const leftSidebarBody = document.getElementById('leftSidebarBody');
    const toggleLeftSidebarBtn = document.getElementById('toggleLeftSidebarBtn');
    let leftCollapsed = false;

    function setLeftCollapsed(collapsed) {
      leftCollapsed = collapsed;
      if (collapsed) {
        leftSidebarBody.classList.add('hidden');
        leftSidebar.classList.remove('max-h-[34vh]');
        toggleLeftSidebarBtn.textContent = '▼ 펼치기';
      } else {
        leftSidebarBody.classList.remove('hidden');
        leftSidebar.classList.add('max-h-[34vh]');
        toggleLeftSidebarBtn.textContent = '▲ 접기';
      }
    }

    toggleLeftSidebarBtn.addEventListener('click', () => setLeftCollapsed(!leftCollapsed));

    // 접힌 상태에서 탭 버튼을 누르면 자동으로 펼쳐줌
    [tabRoomsBtn, tabOpeningsBtn, tabFurnitureBtn].forEach(btn => {
      btn.addEventListener('click', () => {
        if (leftCollapsed && window.innerWidth < 1024) setLeftCollapsed(false);
      });
    });

    const rightSidebar = document.getElementById('rightSidebar');
    const rightSidebarBody = document.getElementById('rightSidebarBody');
    const toggleRightSidebarBtn = document.getElementById('toggleRightSidebarBtn');
    const rightSidebarHeader = document.getElementById('rightSidebarHeader');
    let rightCollapsed = false;

    function setRightCollapsed(collapsed) {
      rightCollapsed = collapsed;
      if (collapsed) {
        rightSidebarBody.classList.add('hidden');
        rightSidebar.classList.remove('max-h-[36vh]');
        rightSidebarHeader.classList.remove('border-b', 'pb-2');
        toggleRightSidebarBtn.textContent = '▲ 펼치기';
      } else {
        rightSidebarBody.classList.remove('hidden');
        rightSidebar.classList.add('max-h-[36vh]');
        rightSidebarHeader.classList.add('border-b', 'pb-2');
        toggleRightSidebarBtn.textContent = '▼ 접기';
      }
    }

    toggleRightSidebarBtn.addEventListener('click', (e) => {
      e.stopPropagation();
      setRightCollapsed(!rightCollapsed);
    });
    rightSidebarHeader.addEventListener('click', () => {
      if (window.innerWidth < 1024) setRightCollapsed(!rightCollapsed);
    });

    document.getElementById('zoomInBtn').addEventListener('click', () => {
      state.zoom = Math.min(1.5, Math.round((state.zoom + 0.1) * 10) / 10);
      applyZoom();
    });

    document.getElementById('zoomOutBtn').addEventListener('click', () => {
      state.zoom = Math.max(0.4, Math.round((state.zoom - 0.1) * 10) / 10);
      applyZoom();
    });

    // 실행 취소 / 다시 실행
    undoBtn.addEventListener('click', undo);
    redoBtn.addEventListener('click', redo);

    // A안 / B안 전환 & 복사
    variantABtn.addEventListener('click', () => switchVariant('A'));
    variantBBtn.addEventListener('click', () => switchVariant('B'));
    copyVariantBtn.addEventListener('click', () => {
      const other = state.activeVariant === 'A' ? 'B' : 'A';
      state.variants[other] = snapshotCurrent();
      saveState();
      showToast(`${state.activeVariant}안의 배치를 ${other}안으로 복사했습니다.`);
    });

    // 잠금 토글
    toggleLockBtn.addEventListener('click', () => {
      state.lockedStructure = !state.lockedStructure;
      toggleLockBtn.className = state.lockedStructure
        ? 'px-2.5 py-1.5 text-xs font-semibold rounded-lg border border-amber-500 bg-amber-50 text-amber-700 hover:bg-amber-100 transition flex items-center gap-1'
        : 'px-2.5 py-1.5 text-xs font-medium rounded-lg border border-slate-200 bg-white text-slate-700 hover:bg-slate-50 transition flex items-center gap-1';
      toggleLockBtn.innerHTML = state.lockedStructure ? '<span>🔒 잠금 중</span>' : '<span>🔓 잠금</span>';
      showToast(state.lockedStructure ? '방과 문/창문이 고정되었습니다.' : '잠금이 해제되었습니다.');
    });

    // 줄자 토글
    toggleRulerBtn.addEventListener('click', () => {
      state.rulerMode = !state.rulerMode;
      toggleRulerBtn.className = state.rulerMode
        ? 'px-2.5 py-1.5 text-xs font-semibold rounded-lg border border-rose-500 bg-rose-50 text-rose-700 hover:bg-rose-100 transition flex items-center gap-1'
        : 'px-2.5 py-1.5 text-xs font-medium rounded-lg border border-slate-200 bg-white text-slate-700 hover:bg-slate-50 transition flex items-center gap-1';
      canvasBoard.classList.toggle('ruler-active', state.rulerMode);
      if (!state.rulerMode) {
        rulerMeasure = null;
        renderRuler();
      } else {
        showToast('캔버스에서 두 지점을 드래그해 거리(cm)를 측정하세요.');
      }
    });

    document.getElementById('manualSaveBtn').addEventListener('click', () => saveState(true));
    document.getElementById('exportJsonBtn').addEventListener('click', exportToJSON);
    const importJsonInput = document.getElementById('importJsonInput');
    document.getElementById('importJsonBtn').addEventListener('click', () => importJsonInput.click());
    importJsonInput.addEventListener('change', (e) => {
      const file = e.target.files && e.target.files[0];
      importFromJSON(file);
      importJsonInput.value = '';
    });

    document.getElementById('resetBtn').addEventListener('click', () => {
      openConfirm('평면도 초기화', '기본 평면도(5개 방)로 되돌리고 추가한 문·창문·가구를 비울까요?', () => {
        state.rooms = JSON.parse(JSON.stringify(DEFAULT_ROOMS));
        state.openings = [];
        state.furniture = [];
        state.selected = null;
        saveState();
        renderAll();
        showToast('초기화되었습니다.');
      });
    });

    document.getElementById('exportPngBtn').addEventListener('click', exportToPNG);

    document.getElementById('confirmCancelBtn').addEventListener('click', closeConfirm);
    document.getElementById('confirmOkBtn').addEventListener('click', () => {
      if (confirmCallback) confirmCallback();
      closeConfirm();
    });

    // 속성 패널 실시간 양방향 입력
    propName.addEventListener('input', () => {
      const obj = getSelectedObject();
      if (!obj) return;
      obj.name = propName.value;
      saveState();
      renderCanvas();
      renderRoomsList();
    });

    propW.addEventListener('input', () => {
      const obj = getSelectedObject();
      if (!obj) return;
      const val = Number(propW.value);
      if (!isNaN(val) && val >= 20) {
        obj.w = Math.min(CANVAS_W, val);
        saveState();
        renderCanvas();
        renderRoomsList();
      }
    });

    propH.addEventListener('input', () => {
      const obj = getSelectedObject();
      if (!obj) return;
      const val = Number(propH.value);
      const minH = state.selected.type === 'opening' ? 6 : 20;
      if (!isNaN(val) && val >= minH) {
        obj.h = Math.min(CANVAS_H, val);
        saveState();
        renderCanvas();
        renderRoomsList();
      }
    });

    propX.addEventListener('input', () => {
      const obj = getSelectedObject();
      if (!obj) return;
      const val = Number(propX.value);
      if (!isNaN(val) && val >= 0) {
        obj.x = Math.min(CANVAS_W - 20, val);
        saveState();
        renderCanvas();
      }
    });

    propY.addEventListener('input', () => {
      const obj = getSelectedObject();
      if (!obj) return;
      const val = Number(propY.value);
      if (!isNaN(val) && val >= 0) {
        obj.y = Math.min(CANVAS_H - 20, val);
        saveState();
        renderCanvas();
      }
    });

    // 회전 버튼 (가구, 문, 창문 공통)
    document.querySelectorAll('.angle-preset-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        const obj = getSelectedObject();
        if (!obj || state.selected.type === 'room') return;
        obj.angle = Number(btn.dataset.angle);
        saveState();
        renderAll();
      });
    });

    document.getElementById('rotate90Btn').addEventListener('click', () => {
      const obj = getSelectedObject();
      if (!obj || state.selected.type === 'room') return;
      obj.angle = ((obj.angle || 0) + 90) % 360;
      saveState();
      renderAll();
    });

    // 문 반전 (경첩 좌우 / 여는 방향 앞뒤)
    document.getElementById('flipXBtn').addEventListener('click', () => {
      const obj = getSelectedObject();
      if (!obj || state.selected.type !== 'opening') return;
      obj.flipX = !obj.flipX;
      saveState();
      renderAll();
    });

    document.getElementById('flipYBtn').addEventListener('click', () => {
      const obj = getSelectedObject();
      if (!obj || state.selected.type !== 'opening') return;
      obj.flipY = !obj.flipY;
      saveState();
      renderAll();
    });

    propColor.addEventListener('input', () => {
      const obj = getSelectedObject();
      if (!obj || state.selected.type === 'opening') return;
      obj.color = propColor.value;
      saveState();
      renderCanvas();
      renderRoomsList();
    });

    document.querySelectorAll('.color-swatch').forEach(btn => {
      btn.addEventListener('click', () => {
        const obj = getSelectedObject();
        if (!obj || state.selected.type === 'opening') return;
        obj.color = btn.dataset.swatch;
        saveState();
        renderAll();
      });
    });

    document.getElementById('deleteBtn').addEventListener('click', deleteSelected);

    // 키보드 단축키
    window.addEventListener('keydown', (e) => {
      if (['INPUT', 'TEXTAREA'].includes(document.activeElement.tagName)) return;

      if ((e.ctrlKey || e.metaKey) && e.key.toLowerCase() === 'z' && !e.shiftKey) {
        e.preventDefault();
        undo();
        return;
      }
      if ((e.ctrlKey || e.metaKey) && (e.key.toLowerCase() === 'y' || (e.shiftKey && e.key.toLowerCase() === 'z'))) {
        e.preventDefault();
        redo();
        return;
      }

      const obj = getSelectedObject();
      if (!obj) return;

      const step = state.snapEnabled ? 10 : 1;
      if (e.key === 'Delete' || e.key === 'Backspace') {
        e.preventDefault();
        deleteSelected();
      } else if ((e.key === 'r' || e.key === 'R') && state.selected.type !== 'room') {
        e.preventDefault();
        obj.angle = ((obj.angle || 0) + 90) % 360;
        saveState();
        renderAll();
      } else if (e.key === 'ArrowLeft') {
        e.preventDefault();
        obj.x = Math.max(0, obj.x - step);
        saveState();
        renderAll();
      } else if (e.key === 'ArrowRight') {
        e.preventDefault();
        obj.x = Math.min(CANVAS_W - 20, obj.x + step);
        saveState();
        renderAll();
      } else if (e.key === 'ArrowUp') {
        e.preventDefault();
        obj.y = Math.max(0, obj.y - step);
        saveState();
        renderAll();
      } else if (e.key === 'ArrowDown') {
        e.preventDefault();
        obj.y = Math.min(CANVAS_H - 20, obj.y + step);
        saveState();
        renderAll();
      }
    });

    // 초기화
    window.onload = () => {
      loadState();
      renderOpeningsCatalog();
      renderCatalog();
      updateVariantUI();
      updateHistoryButtons();
      applyZoom();
      renderAll();
      // 모바일 화면에서는 처음에 선택 속성 칸을 접어 평면도를 넓게 표시
      if (window.innerWidth < 1024) {
        setRightCollapsed(true);
      }
      const statusEl = document.getElementById('autoSaveStatus');
      if (statusEl && localStorage.getItem(STORAGE_KEY)) {
        statusEl.textContent = '이전 상태 복원됨';
      }
    };
  </script>
</body>
</html>
