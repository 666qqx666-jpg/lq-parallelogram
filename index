import React, { useState, useRef, useCallback } from 'react';
import { Info, Move } from 'lucide-react';

const App = () => {
  // 初始状态：定义三个独立顶点A, B, C，D点由平行四边形法则自动计算
  const [points, setPoints] = useState({
    A: { x: 250, y: 150 },
    B: { x: 150, y: 350 },
    C: { x: 500, y: 350 },
    D: { x: 600, y: 150 }, // 初始状态也符合 D = A + C - B
  });

  const [draggingPoint, setDraggingPoint] = useState(null);
  const svgRef = useRef(null);

  // 获取鼠标/触摸点在SVG中的真实坐标
  const getSVGCoordinates = (e) => {
    const svg = svgRef.current;
    if (!svg) return { x: 0, y: 0 };
    const CTM = svg.getScreenCTM();
    // 兼容触摸屏和鼠标
    const clientX = e.touches ? e.touches[0].clientX : e.clientX;
    const clientY = e.touches ? e.touches[0].clientY : e.clientY;
    return {
      x: (clientX - CTM.e) / CTM.a,
      y: (clientY - CTM.f) / CTM.d
    };
  };

  const handlePointerDown = (pointId, e) => {
    e.preventDefault();
    setDraggingPoint(pointId);
  };

  const handlePointerMove = useCallback((e) => {
    if (!draggingPoint) return;
    e.preventDefault();

    const newPos = getSVGCoordinates(e);

    setPoints((prev) => {
      // 核心算法：拖动任意一点时，保持平行四边形性质 (向量 AD = 向量 BC)
      // 数学推导: D - A = C - B  =>  D = A + C - B, C = B + D - A 等
      if (draggingPoint === 'A') {
        return {
          ...prev,
          A: newPos,
          D: { x: newPos.x + prev.C.x - prev.B.x, y: newPos.y + prev.C.y - prev.B.y }
        };
      } else if (draggingPoint === 'B') {
        return {
          ...prev,
          B: newPos,
          D: { x: prev.A.x + prev.C.x - newPos.x, y: prev.A.y + prev.C.y - newPos.y }
        };
      } else if (draggingPoint === 'C') {
        return {
          ...prev,
          C: newPos,
          D: { x: prev.A.x + newPos.x - prev.B.x, y: prev.A.y + newPos.y - prev.B.y }
        };
      } else if (draggingPoint === 'D') {
        return {
          ...prev,
          D: newPos,
          C: { x: prev.B.x + newPos.x - prev.A.x, y: prev.B.y + newPos.y - prev.A.y }
        };
      }
      return prev;
    });
  }, [draggingPoint]);

  const handlePointerUp = () => {
    setDraggingPoint(null);
  };

  // --- 几何数据计算 ---
  // 计算两点间距离 (缩放系数用于模拟真实的厘米感，这里除以40)
  const getDistance = (p1, p2) => {
    const dist = Math.sqrt(Math.pow(p2.x - p1.x, 2) + Math.pow(p2.y - p1.y, 2));
    return (dist / 40).toFixed(1); 
  };

  // 计算夹角 (利用向量点乘求出内角 [0, 180]度)
  const getAngle = (p1, p2, p3) => {
    const dx1 = p1.x - p2.x;
    const dy1 = p1.y - p2.y;
    const dx2 = p3.x - p2.x;
    const dy2 = p3.y - p2.y;

    const dot = dx1 * dx2 + dy1 * dy2;
    const mag1 = Math.sqrt(dx1 * dx1 + dy1 * dy1);
    const mag2 = Math.sqrt(dx2 * dx2 + dy2 * dy2);

    let cosTheta = dot / (mag1 * mag2);
    // 防止浮点精度溢出导致NaN
    cosTheta = Math.max(-1, Math.min(1, cosTheta));
    return (Math.acos(cosTheta) * 180 / Math.PI).toFixed(1);
  };

  // 实时边长
  const lenAB = getDistance(points.A, points.B);
  const lenCD = getDistance(points.C, points.D);
  const lenAD = getDistance(points.A, points.D);
  const lenBC = getDistance(points.B, points.C);

  // 实时角度
  const angleA = getAngle(points.D, points.A, points.B);
  const angleB = getAngle(points.A, points.B, points.C);
  const angleC = getAngle(points.B, points.C, points.D);
  const angleD = getAngle(points.C, points.D, points.A);

  // 计算多边形中心点，用于自动向外推移字母标签
  const cx = (points.A.x + points.B.x + points.C.x + points.D.x) / 4;
  const cy = (points.A.y + points.B.y + points.C.y + points.D.y) / 4;
  const getLabelPos = (p) => {
    const dx = p.x - cx;
    const dy = p.y - cy;
    const len = Math.sqrt(dx * dx + dy * dy);
    // 固定推移距离为30px
    return { x: p.x + (dx / len) * 30, y: p.y + (dy / len) * 30 };
  };

  return (
    <div className="min-h-screen bg-slate-50 p-4 md:p-8 font-sans text-slate-800 selection:bg-blue-100">
      <div className="max-w-5xl mx-auto space-y-6">
        
        {/* 头部信息 */}
        <header className="bg-white rounded-2xl p-6 shadow-sm border border-slate-100 flex items-start gap-4">
          <div className="p-3 bg-blue-50 text-blue-600 rounded-xl">
            <Move size={28} />
          </div>
          <div>
            <h1 className="text-2xl font-bold text-slate-800 mb-2">4.2 平行四边形的性质探究</h1>
            <p className="text-slate-600 flex items-center gap-2">
              <Info size={16} className="text-slate-400" />
              请同学上台互动：拖动下方画布中平行四边形的<strong className="text-blue-600">任意顶点 (A, B, C, D)</strong>，随意改变它的形状和大小，观察下方数据的变化规律。
            </p>
          </div>
        </header>

        {/* 动态画布区 */}
        <div 
          className="bg-white rounded-2xl shadow-sm border border-slate-200 overflow-hidden relative touch-none select-none"
        >
          <svg
            ref={svgRef}
            className="w-full h-[500px] cursor-crosshair"
            onMouseMove={handlePointerMove}
            onMouseUp={handlePointerUp}
            onMouseLeave={handlePointerUp}
            onTouchMove={handlePointerMove}
            onTouchEnd={handlePointerUp}
            onTouchCancel={handlePointerUp}
          >
            {/* 网格背景 */}
            <defs>
              <pattern id="grid" width="40" height="40" patternUnits="userSpaceOnUse">
                <path d="M 40 0 L 0 0 0 40" fill="none" stroke="#f1f5f9" strokeWidth="1"/>
              </pattern>
            </defs>
            <rect width="100%" height="100%" fill="url(#grid)" />

            {/* 平行四边形背景填充 */}
            <polygon
              points={`${points.A.x},${points.A.y} ${points.B.x},${points.B.y} ${points.C.x},${points.C.y} ${points.D.x},${points.D.y}`}
              fill="#eff6ff"
              opacity="0.6"
            />

            {/* 四条边 (分色显示) */}
            {/* AB 和 CD 用蓝色 */}
            <line x1={points.A.x} y1={points.A.y} x2={points.B.x} y2={points.B.y} stroke="#3b82f6" strokeWidth="4" />
            <line x1={points.C.x} y1={points.C.y} x2={points.D.x} y2={points.D.y} stroke="#3b82f6" strokeWidth="4" />
            
            {/* AD 和 BC 用绿色 */}
            <line x1={points.A.x} y1={points.A.y} x2={points.D.x} y2={points.D.y} stroke="#10b981" strokeWidth="4" />
            <line x1={points.B.x} y1={points.B.y} x2={points.C.x} y2={points.C.y} stroke="#10b981" strokeWidth="4" />

            {/* 顶点及标签 */}
            {['A', 'B', 'C', 'D'].map((pointId) => {
              const p = points[pointId];
              const labelPos = getLabelPos(p);
              return (
                <g key={pointId}>
                  <text
                    x={labelPos.x}
                    y={labelPos.y}
                    dominantBaseline="middle"
                    textAnchor="middle"
                    className="text-xl font-bold fill-slate-700 pointer-events-none"
                  >
                    {pointId}
                  </text>
                  <circle
                    cx={p.x}
                    cy={p.y}
                    r={12}
                    fill="white"
                    stroke={draggingPoint === pointId ? "#2563eb" : "#475569"}
                    strokeWidth="3"
                    className="cursor-grab active:cursor-grabbing hover:fill-blue-50 transition-colors"
                    onMouseDown={(e) => handlePointerDown(pointId, e)}
                    onTouchStart={(e) => handlePointerDown(pointId, e)}
                  />
                </g>
              );
            })}
          </svg>
        </div>

        {/* 实时数据反馈看板 */}
        <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
          
          {/* 边长数据卡片 */}
          <div className="bg-white rounded-2xl p-6 shadow-sm border border-slate-100">
            <h3 className="text-lg font-bold text-slate-800 mb-4 flex items-center gap-2">
              <span className="w-2 h-6 bg-blue-500 rounded-full"></span>
              性质一：对边关系
            </h3>
            <div className="grid grid-cols-2 gap-4">
              <div className="bg-blue-50 rounded-xl p-4 border border-blue-100 flex flex-col items-center">
                <span className="text-blue-600 font-semibold mb-1">边 AB</span>
                <span className="text-3xl font-bold text-blue-700">{lenAB} <span className="text-base font-normal">cm</span></span>
              </div>
              <div className="bg-blue-50 rounded-xl p-4 border border-blue-100 flex flex-col items-center">
                <span className="text-blue-600 font-semibold mb-1">边 CD</span>
                <span className="text-3xl font-bold text-blue-700">{lenCD} <span className="text-base font-normal">cm</span></span>
              </div>
              <div className="bg-emerald-50 rounded-xl p-4 border border-emerald-100 flex flex-col items-center">
                <span className="text-emerald-600 font-semibold mb-1">边 AD</span>
                <span className="text-3xl font-bold text-emerald-700">{lenAD} <span className="text-base font-normal">cm</span></span>
              </div>
              <div className="bg-emerald-50 rounded-xl p-4 border border-emerald-100 flex flex-col items-center">
                <span className="text-emerald-600 font-semibold mb-1">边 BC</span>
                <span className="text-3xl font-bold text-emerald-700">{lenBC} <span className="text-base font-normal">cm</span></span>
              </div>
            </div>
            <div className="mt-4 text-center text-slate-600 bg-slate-50 py-2 rounded-lg text-sm border border-slate-100">
              猜想验证：平行四边形的 <strong>对边相等</strong>
            </div>
          </div>

          {/* 角度数据卡片 */}
          <div className="bg-white rounded-2xl p-6 shadow-sm border border-slate-100">
            <h3 className="text-lg font-bold text-slate-800 mb-4 flex items-center gap-2">
              <span className="w-2 h-6 bg-orange-500 rounded-full"></span>
              性质二：对角关系
            </h3>
            <div className="grid grid-cols-2 gap-4">
              <div className="bg-orange-50 rounded-xl p-4 border border-orange-100 flex flex-col items-center">
                <span className="text-orange-600 font-semibold mb-1">∠A</span>
                <span className="text-3xl font-bold text-orange-700">{angleA}°</span>
              </div>
              <div className="bg-orange-50 rounded-xl p-4 border border-orange-100 flex flex-col items-center">
                <span className="text-orange-600 font-semibold mb-1">∠C</span>
                <span className="text-3xl font-bold text-orange-700">{angleC}°</span>
              </div>
              <div className="bg-purple-50 rounded-xl p-4 border border-purple-100 flex flex-col items-center">
                <span className="text-purple-600 font-semibold mb-1">∠B</span>
                <span className="text-3xl font-bold text-purple-700">{angleB}°</span>
              </div>
              <div className="bg-purple-50 rounded-xl p-4 border border-purple-100 flex flex-col items-center">
                <span className="text-purple-600 font-semibold mb-1">∠D</span>
                <span className="text-3xl font-bold text-purple-700">{angleD}°</span>
              </div>
            </div>
            <div className="mt-4 text-center text-slate-600 bg-slate-50 py-2 rounded-lg text-sm border border-slate-100">
              猜想验证：平行四边形的 <strong>对角相等</strong>
            </div>
          </div>

        </div>
      </div>
    </div>
  );
};

export default App;