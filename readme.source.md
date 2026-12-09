```aura width=800 height=340 link="https://riyasf.com/"
<div style={{
  width: '100%', height: '100%', display: 'flex', flexDirection: 'column',
  position: 'relative', overflow: 'hidden',
  background: '#0B0F17', borderRadius: 20,
  border: '1px solid rgba(93,201,226,0.22)',
  fontFamily: 'Inter', padding: '36px 44px',
}}>

  <style>{`
      @keyframes ra-route {
        0%   { transform: translateX(0px); opacity: 0; }
        12%  { opacity: 1; }
        78%  { opacity: 1; }
        100% { transform: translateX(298px); opacity: 0; }
      }
      @keyframes ra-pulse {
        0%, 100% { opacity: 1; }
        50%      { opacity: 0.3; }
      }
      @keyframes ra-breathe {
        0%, 100% { opacity: 0.7; }
        50%      { opacity: 1; }
      }
      #ra-live   { animation: ra-pulse 2.4s ease-in-out infinite; }
      #ra-glow-1 { animation: ra-breathe 9s ease-in-out infinite; }
      #ra-dot-1  { animation: ra-route 2.8s cubic-bezier(0.45, 0, 0.25, 1) infinite; }
      #ra-dot-2  { animation: ra-route 2.8s cubic-bezier(0.45, 0, 0.25, 1) 0.45s infinite; }
      #ra-dot-3  { animation: ra-route 2.8s cubic-bezier(0.45, 0, 0.25, 1) 0.9s infinite; }
      @media (prefers-reduced-motion: reduce) {
        #ra-live, #ra-glow-1, #ra-dot-1, #ra-dot-2, #ra-dot-3 { animation: none; }
      }
    `}</style>

  <svg width="800" height="340" style={{ position: 'absolute', top: 0, left: 0 }}>
    <defs>
      <radialGradient id="ra-g1" cx="50%" cy="50%" r="50%">
        <stop offset="0%" stopColor="rgba(0,173,216,0.42)" />
        <stop offset="55%" stopColor="rgba(0,173,216,0.10)" />
        <stop offset="100%" stopColor="rgba(0,173,216,0)" />
      </radialGradient>
      <radialGradient id="ra-g2" cx="50%" cy="50%" r="50%">
        <stop offset="0%" stopColor="rgba(206,50,98,0.24)" />
        <stop offset="100%" stopColor="rgba(206,50,98,0)" />
      </radialGradient>
    </defs>
    <ellipse id="ra-glow-1" cx="710" cy="10" rx="340" ry="210" fill="url(#ra-g1)" />
    <ellipse cx="20" cy="350" rx="260" ry="150" fill="url(#ra-g2)" />
  </svg>

  <div style={{ display: 'flex', alignItems: 'center', gap: 10 }}>
    <div style={{ display: 'flex', width: 10, height: 10 }} />
    <div style={{
      display: 'flex', fontSize: 14, fontWeight: 700, letterSpacing: '3px',
      color: '#5DC9E2', lineHeight: 1,
    }}>HI THERE, I'M</div>
  </div>

  <div style={{
    display: 'flex', marginTop: 12, fontSize: 60, fontWeight: 700,
    letterSpacing: '-1.5px', color: '#FFFFFF', lineHeight: 1,
  }}>Riyas F</div>

  <div style={{ display: 'flex', flexDirection: 'column', gap: 8, marginTop: 30 }}>
    {[
      { path: '/building', value: 'BosPro' },
      { path: '/learning', value: 'Go · Gin' },
      { path: '/contact', value: 'riyasf.com' },
    ].map(function (r, i) {
      return (
        <div key={r.path} style={{
          display: 'flex', alignItems: 'center', height: 46, padding: '0 16px',
          borderRadius: 12, background: 'rgba(255,255,255,0.04)',
          border: '1px solid rgba(255,255,255,0.08)',
        }}>
          <div style={{
            display: 'flex', alignItems: 'center', justifyContent: 'center',
            width: 52, height: 26, borderRadius: 7,
            background: 'rgba(0,173,216,0.14)', border: '1px solid rgba(0,173,216,0.45)',
            color: '#5DC9E2', fontSize: 13, fontWeight: 700, letterSpacing: '1px',
          }}>GET</div>
          <div style={{
            display: 'flex', width: 112, marginLeft: 16,
            fontSize: 19, fontWeight: 400, color: '#9FB3C8',
          }}>{r.path}</div>
          <div style={{ display: 'flex', width: 330, height: 46 }} />
          <div style={{
            display: 'flex', marginLeft: 16,
            fontSize: 20, fontWeight: 700, color: '#FFFFFF',
          }}>{r.value}</div>
        </div>
      );
    })}
  </div>

  <svg width="800" height="340" style={{ position: 'absolute', top: 0, left: 0 }}>
    <circle id="ra-live" cx="49" cy="43" r="4" fill="#5DC9E2" />
    {[171, 225, 279].map(function (y, i) {
      return (
        <g key={y}>
          <line x1="247" y1={y} x2="553" y2={y} stroke="rgba(93,201,226,0.30)"
            strokeWidth="1.5" strokeDasharray="1 7" strokeLinecap="round" />
          <path d={'M553 ' + (y - 6) + ' L561 ' + y + ' L553 ' + (y + 6)} fill="none"
            stroke="#5DC9E2" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round" />
          <circle id={'ra-dot-' + (i + 1)} cx="249" cy={y} r="4" fill="#5DC9E2" />
        </g>
      );
    })}
  </svg>
</div>
```

<p align="center">
  <img src="https://github.com/user-attachments/assets/be9a3be9-5927-44e8-bc68-594f98ebc3f2" alt="Dancing gopher" />
</p>
