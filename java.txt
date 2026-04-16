const glitchBtn = document.getElementById("glitchBtn");
const heroTitle = document.querySelector(".hero h1");
const panels = document.querySelectorAll(".panel");
const hero = document.getElementById("hero");
const warpTunnel = document.getElementById("warpTunnel");

if (glitchBtn) {
  glitchBtn.addEventListener("click", () => {
    document.body.classList.add("glitch");
    if (heroTitle) heroTitle.classList.add("glitch");

    setTimeout(() => {
      document.body.classList.remove("glitch");
      if (heroTitle) heroTitle.classList.remove("glitch");
    }, 350);

    glitchBtn.textContent = "SIGNAL SENT";
    setTimeout(() => {
      glitchBtn.textContent = "APPLY SIGNAL";
    }, 1500);
  });
}

const observer = new IntersectionObserver((entries) => {
  entries.forEach((entry) => {
    if (entry.isIntersecting) {
      entry.target.animate(
        [
          { opacity: 0, transform: "translateY(40px)" },
          { opacity: 1, transform: "translateY(0)" }
        ],
        {
          duration: 700,
          easing: "ease-out",
          fill: "forwards"
        }
      );
      observer.unobserve(entry.target);
    }
  });
}, { threshold: 0.15 });

panels.forEach((panel) => {
  panel.style.opacity = "0";
  observer.observe(panel);
});

function createTunnelBurst(intensity = 1) {
  if (!warpTunnel) return;

  const lineCount = 8 + Math.floor(intensity * 8);

  for (let i = 0; i < lineCount; i++) {
    const line = document.createElement("div");
    line.className = "tunnel-line";

    const angle = (360 / lineCount) * i + (Math.random() * 14 - 7);
    const rad = angle * Math.PI / 180;

    const startDistance = 8 + Math.random() * 18;
    const midDistance = 80 + Math.random() * 80;
    const endDistance = 340 + Math.random() * 180;

    const width = 2 + Math.random() * 2.2;
    const length = 110 + Math.random() * 120;

    line.style.width = `${width}px`;
    line.style.height = `${length}px`;

    warpTunnel.appendChild(line);

    const x1 = Math.cos(rad) * startDistance;
    const y1 = Math.sin(rad) * startDistance;

    const x2 = Math.cos(rad) * midDistance;
    const y2 = Math.sin(rad) * midDistance;

    const x3 = Math.cos(rad) * endDistance;
    const y3 = Math.sin(rad) * endDistance;

    line.animate(
      [
        {
          transform: `translate(-50%, -50%) translate(${x1}px, ${y1}px) rotate(${angle + 90}deg) scaleY(0.15)`,
          opacity: 0
        },
        {
          transform: `translate(-50%, -50%) translate(${x2}px, ${y2}px) rotate(${angle + 90}deg) scaleY(1.2)`,
          opacity: 0.95
        },
        {
          transform: `translate(-50%, -50%) translate(${x3}px, ${y3}px) rotate(${angle + 90}deg) scaleY(2.4)`,
          opacity: 0
        }
      ],
      {
        duration: 520,
        easing: "ease-out"
      }
    );

    setTimeout(() => line.remove(), 560);
  }
}

let ticking = false;
let lastBurst = 0;

window.addEventListener("scroll", () => {
  if (!hero || ticking) return;

  ticking = true;

  requestAnimationFrame(() => {
    const scrollY = window.scrollY;
    const ratio = Math.min(scrollY / 500, 1);

    hero.style.transform = `
      translateY(-${ratio * 120}px)
      scale(${1 - ratio * 0.24})
    `;
    hero.style.opacity = 1 - ratio * 0.48;
    hero.style.filter = `blur(${ratio * 2.4}px) brightness(${1 - ratio * 0.1})`;

    const now = performance.now();
    if (now - lastBurst > 90 && ratio > 0.03) {
      createTunnelBurst(ratio);
      lastBurst = now;
    }

    ticking = false;
  });
});

/* ===== SPEC MIND MAP ===== */
const specMapViewport = document.getElementById("specMapViewport");
const specMindmap = document.getElementById("specMindmap");

if (specMapViewport && specMindmap) {
  initSpecMindmap();
}

function initSpecMindmap() {
  const NS = "http://www.w3.org/2000/svg";
  const WORLD_W = 2400;
  const WORLD_H = 1200;
  const ROOT_X = WORLD_W / 2;
  const ROOT_Y = WORLD_H / 2;

  const LEVEL_GAP_X = 320;
  const SIBLING_GAP_Y = 190;
  const CHILD_GAP_Y = 110;

  const mapData = {
    text: "SPEC",
    side: "center",
    open: false,
    children: [
      {
        text: "학력 및 전공",
        side: "left",
        open: true,
        children: [
          { text: "동양미래대학교", side: "left" },
          { text: "로봇소프트웨어학과", side: "left" }
        ]
      },
      {
        text: "자격 및 역량",
        side: "left",
        open: true,
        children: [
          { text: "전자기기기능사", side: "left" },
          { text: "전자 회로 이해", side: "left" },
          { text: "구조 파악 능력", side: "left" },
          { text: "직무 연계 지식", side: "left" }
        ]
      },
      {
        text: "교육 이수",
        side: "right",
        open: true,
        children: [
          { text: "반도체 부트캠프", side: "right" },
          { text: "심화과정 이수", side: "right" }
        ]
      },
      {
        text: "현재 상태",
        side: "right",
        open: true,
        children: [
          { text: "대학 재학생", side: "right" },
          { text: "실무 역량 강화", side: "right" }
        ]
      }
    ]
  };

  let panX = 0;
  let panY = 0;
  let scale = 1;

  let isDragging = false;
  let dragMoved = false;
  let startClientX = 0;
  let startClientY = 0;
  let startPanX = 0;
  let startPanY = 0;

  function fitInitialView() {
    const vw = specMapViewport.clientWidth;
    const vh = specMapViewport.clientHeight;

    scale = Math.min(vw / 1900, vh / 900);
    scale = Math.max(0.42, Math.min(1, scale));

    panX = vw / 2 - ROOT_X * scale;
    panY = vh / 2 - ROOT_Y * scale;
  }

  function measureText(text, fontSize = 18, fontWeight = 700) {
    const canvas = measureText.canvas || (measureText.canvas = document.createElement("canvas"));
    const ctx = canvas.getContext("2d");
    ctx.font = `${fontWeight} ${fontSize}px Arial`;
    return Math.ceil(ctx.measureText(text).width);
  }

  function nodeSize(node, level) {
    if (level === 0) return { w: 220, h: 56 };
    if (level === 1) return { w: Math.max(180, measureText(node.text, 19, 800) + 46), h: 54 };
    return { w: Math.max(145, measureText(node.text, 15, 700) + 36), h: 44 };
  }

  function visibleChildren(node) {
    return node.children && node.open ? node.children : [];
  }

  function subtreeHeight(node, level) {
    const size = nodeSize(node, level);
    const kids = visibleChildren(node);
    if (!kids.length) return size.h;

    const heights = kids.map((kid) => subtreeHeight(kid, level + 1));
    const total = heights.reduce((a, b) => a + b, 0) + CHILD_GAP_Y * (heights.length - 1);
    return Math.max(size.h, total);
  }

  function assignPositions(node, x, y, level = 0) {
    node.level = level;
    node.x = x;
    node.y = y;

    const kids = visibleChildren(node);
    if (!kids.length) return;

    const heights = kids.map((kid) => subtreeHeight(kid, level + 1));
    const totalHeight = heights.reduce((a, b) => a + b, 0) + CHILD_GAP_Y * (heights.length - 1);
    let top = y - totalHeight / 2;

    kids.forEach((child, i) => {
      const h = heights[i];
      const cy = top + h / 2;
      const dir = child.side === "left" ? -1 : 1;
      const cx = x + dir * LEVEL_GAP_X;
      assignPositions(child, cx, cy, level + 1);
      top += h + CHILD_GAP_Y;
    });
  }

  function distributeRootSide(nodes, side) {
    if (!nodes.length) return;

    const heights = nodes.map((node) => subtreeHeight(node, 1));
    const total = heights.reduce((a, b) => a + b, 0) + SIBLING_GAP_Y * (nodes.length - 1);
    let top = ROOT_Y - total / 2;

    nodes.forEach((node, i) => {
      const h = heights[i];
      const cy = top + h / 2;
      const x = ROOT_X + (side === "left" ? -LEVEL_GAP_X : LEVEL_GAP_X);
      assignPositions(node, x, cy, 1);
      top += h + SIBLING_GAP_Y;
    });
  }

  function curvePath(parent, child) {
    const pSize = nodeSize(parent, parent.level);
    const cSize = nodeSize(child, child.level);

    const startX = child.side === "left" ? parent.x - pSize.w / 2 : parent.x + pSize.w / 2;
    const endX = child.side === "left" ? child.x + cSize.w / 2 : child.x - cSize.w / 2;
    const startY = parent.y;
    const endY = child.y;

    const dx = Math.abs(endX - startX);
    const c1x = child.side === "left" ? startX - dx * 0.38 : startX + dx * 0.38;
    const c2x = child.side === "left" ? endX + dx * 0.38 : endX - dx * 0.38;

    return `M ${startX} ${startY} C ${c1x} ${startY}, ${c2x} ${endY}, ${endX} ${endY}`;
  }

  function createSVG(tag, attrs = {}) {
    const el = document.createElementNS(NS, tag);
    for (const [k, v] of Object.entries(attrs)) {
      el.setAttribute(k, v);
    }
    return el;
  }

  function drawConnections(node, layer) {
    const kids = visibleChildren(node);
    kids.forEach((child) => {
      const path = createSVG("path", {
        d: curvePath(node, child),
        class: "spec-map-link"
      });
      layer.appendChild(path);
      drawConnections(child, layer);
    });
  }

  function drawChildren(node, linksLayer, nodesLayer) {
    const kids = visibleChildren(node);
    kids.forEach((child) => {
      drawNode(child, nodesLayer);
      drawChildren(child, linksLayer, nodesLayer);
    });
  }

  function drawNode(node, layer) {
    const { w, h } = nodeSize(node, node.level);

    const classes = ["spec-node-group"];
    if (node.children) classes.push("branch");
    else classes.push("leaf");
    if (node.open) classes.push("open");
    if (node.level === 0 && node.open) classes.push("root-open");

    const group = createSVG("g", {
      class: classes.join(" ")
    });

    const rect = createSVG("rect", {
      x: node.x - w / 2,
      y: node.y - h / 2,
      width: w,
      height: h,
      class: `spec-node-box ${node.level === 0 ? "root" : ""}`
    });

    const text = createSVG("text", {
      x: node.x,
      y: node.y + 1,
      class: `spec-node-text ${node.level === 0 ? "root" : ""}`
    });
    text.textContent = node.text;

    group.appendChild(rect);
    group.appendChild(text);

    if (node.children) {
      group.addEventListener("click", (e) => {
        if (dragMoved) return;
        e.stopPropagation();
        node.open = !node.open;
        renderSpecMap();
      });
    }

    layer.appendChild(group);
  }

  function renderSpecMap() {
    specMindmap.innerHTML = "";
    specMindmap.setAttribute("viewBox", `0 0 ${specMapViewport.clientWidth} ${specMapViewport.clientHeight}`);

    mapData.level = 0;
    mapData.x = ROOT_X;
    mapData.y = ROOT_Y;

    const leftChildren = mapData.children.filter((node) => node.side === "left");
    const rightChildren = mapData.children.filter((node) => node.side === "right");

    if (mapData.open) {
      distributeRootSide(leftChildren, "left");
      distributeRootSide(rightChildren, "right");
    }

    const world = createSVG("g", {
      transform: `translate(${panX}, ${panY}) scale(${scale})`
    });
    specMindmap.appendChild(world);

    const linksLayer = createSVG("g");
    const nodesLayer = createSVG("g");

    world.appendChild(linksLayer);
    world.appendChild(nodesLayer);

    drawConnections(mapData, linksLayer);
    drawNode(mapData, nodesLayer);
    drawChildren(mapData, linksLayer, nodesLayer);
  }

  function zoomAt(clientX, clientY, factor) {
    const prevScale = scale;
    const nextScale = Math.max(0.35, Math.min(2.2, scale * factor));
    if (nextScale === prevScale) return;

    const rect = specMindmap.getBoundingClientRect();
    const sx = clientX - rect.left;
    const sy = clientY - rect.top;

    const worldX = (sx - panX) / prevScale;
    const worldY = (sy - panY) / prevScale;

    scale = nextScale;
    panX = sx - worldX * scale;
    panY = sy - worldY * scale;

    renderSpecMap();
  }

  specMapViewport.addEventListener("mousedown", (e) => {
    if (e.button !== 0) return;
    isDragging = true;
    dragMoved = false;
    startClientX = e.clientX;
    startClientY = e.clientY;
    startPanX = panX;
    startPanY = panY;
    specMapViewport.classList.add("dragging");
  });

  window.addEventListener("mousemove", (e) => {
    if (!isDragging) return;

    const dx = e.clientX - startClientX;
    const dy = e.clientY - startClientY;

    if (Math.abs(dx) > 3 || Math.abs(dy) > 3) {
      dragMoved = true;
    }

    panX = startPanX + dx;
    panY = startPanY + dy;
    renderSpecMap();
  });

  window.addEventListener("mouseup", () => {
    isDragging = false;
    specMapViewport.classList.remove("dragging");
    setTimeout(() => {
      dragMoved = false;
    }, 0);
  });

  specMapViewport.addEventListener("wheel", (e) => {
    e.preventDefault();
    const factor = e.deltaY < 0 ? 1.1 : 0.9;
    zoomAt(e.clientX, e.clientY, factor);
  }, { passive: false });

  specMapViewport.addEventListener("dblclick", () => {
    fitInitialView();
    renderSpecMap();
  });

  window.addEventListener("resize", () => {
    fitInitialView();
    renderSpecMap();
  });

  fitInitialView();
  renderSpecMap();
}