# Vi-cua-ToanHuy
import { useState, useEffect, useCallback } from "react";

const fmt = (n) =>
  new Intl.NumberFormat("vi-VN", { style: "currency", currency: "VND" }).format(n || 0);

const nowISO = () => new Date().toISOString().slice(0, 16);

const fmtDT = (iso) => {
  if (!iso) return "";
  const d = new Date(iso);
  return d.toLocaleString("vi-VN", {
    day: "2-digit", month: "2-digit", year: "numeric",
    hour: "2-digit", minute: "2-digit",
  });
};

const uid = () => Math.random().toString(36).slice(2) + Date.now().toString(36);

const CATEGORIES = {
  expense: ["🍜 Ăn uống", "🛒 Mua sắm", "🏠 Nhà cửa", "🚗 Di chuyển", "💊 Sức khỏe", "📚 Giáo dục", "🎮 Giải trí", "👗 Quần áo", "💡 Hóa đơn", "📦 Khác"],
  income: ["💼 Lương", "🎁 Thưởng", "📈 Đầu tư", "🏦 Lãi ngân hàng", "💰 Thu nhập phụ", "🎀 Quà tặng", "📦 Khác"],
};

const C = {
  bg: "#0f172a", surface: "#1e293b", surface2: "#334155",
  border: "#334155", text: "#f1f5f9", sub: "#94a3b8",
  accent: "#6366f1", green: "#10b981", red: "#ef4444", yellow: "#f59e0b",
};

const S = {
  app: { minHeight: "100vh", background: C.bg, color: C.text, fontFamily: "'Segoe UI', sans-serif", paddingBottom: 80, maxWidth: 480, margin: "0 auto" },
  header: { background: C.surface, padding: "14px 20px", display: "flex", justifyContent: "space-between", alignItems: "center", borderBottom: `1px solid ${C.border}`, position: "sticky", top: 0, zIndex: 100 },
  headerLogo: { fontWeight: 800, fontSize: 18, letterSpacing: 1 },
  logoutBtn: { background: "none", border: `1px solid ${C.border}`, color: C.sub, padding: "5px 12px", borderRadius: 8, cursor: "pointer", fontSize: 13 },
  nav: { position: "fixed", bottom: 0, left: "50%", transform: "translateX(-50%)", width: "100%", maxWidth: 480, background: C.surface, borderTop: `1px solid ${C.border}`, display: "flex", zIndex: 200 },
  navBtn: { flex: 1, background: "none", border: "none", color: C.sub, padding: "10px 0 8px", cursor: "pointer", display: "flex", flexDirection: "column", alignItems: "center" },
  navBtnActive: { color: C.accent },
  block1: { background: `linear-gradient(135deg, ${C.accent}, #8b5cf6)`, padding: "32px 24px", textAlign: "center" },
  block1Label: { margin: 0, color: "rgba(255,255,255,.7)", fontSize: 12, fontWeight: 700, letterSpacing: 2 },
  block1Amount: { margin: "8px 0 4px", fontSize: 38, fontWeight: 900, color: "#fff" },
  block1Sub: { margin: 0, color: "rgba(255,255,255,.6)", fontSize: 12 },
  block: { background: C.surface, margin: "12px 12px 0", borderRadius: 16, padding: "20px 16px", border: `1px solid ${C.border}` },
  blockTitle: { margin: "0 0 16px", fontWeight: 800, fontSize: 16 },
  walletGrid: { display: "grid", gridTemplateColumns: "1fr 1fr", gap: 12 },
  walletCard: { borderRadius: 12, padding: "16px 12px", border: "1.5px solid", textAlign: "center" },
  walletLabel: { margin: "6px 0 4px", fontSize: 12, fontWeight: 700 },
  walletAmount: { margin: "0 0 10px", fontWeight: 800, fontSize: 18, color: C.text },
  editBtn: { background: "none", border: "1.5px solid", borderRadius: 8, padding: "5px 10px", fontSize: 12, cursor: "pointer", fontWeight: 600 },
  typeToggle: { display: "flex", background: C.surface2, borderRadius: 10, padding: 4, marginBottom: 14 },
  typeBtn: { flex: 1, background: "none", border: "none", color: C.sub, padding: "9px 0", borderRadius: 8, cursor: "pointer", fontWeight: 700, fontSize: 14 },
  typeBtnExpense: { background: "#ef44441a", color: C.red },
  typeBtnIncome: { background: "#10b9811a", color: C.green },
  label: { margin: "0 0 6px", fontSize: 12, color: C.sub, fontWeight: 600 },
  input: { width: "100%", background: C.surface2, border: `1px solid ${C.border}`, color: C.text, borderRadius: 10, padding: "11px 12px", fontSize: 15, marginBottom: 12, boxSizing: "border-box", outline: "none" },
  select: { width: "100%", background: C.surface2, border: `1px solid ${C.border}`, color: C.text, borderRadius: 10, padding: "11px 12px", fontSize: 15, marginBottom: 12, boxSizing: "border-box", outline: "none" },
  sourceRow: { display: "flex", gap: 8, marginBottom: 12 },
  sourceBtn: { flex: 1, background: C.surface2, border: `1.5px solid ${C.border}`, color: C.sub, borderRadius: 10, padding: "10px 0", cursor: "pointer", fontWeight: 600, fontSize: 14 },
  sourceBtnActive: { background: `${C.accent}22`, borderColor: C.accent, color: C.accent },
  checkRow: { display: "flex", alignItems: "center", fontSize: 14, color: C.sub, marginBottom: 12, cursor: "pointer" },
  btnPrimary: { width: "100%", background: C.accent, color: "#fff", border: "none", borderRadius: 10, padding: "13px 0", fontSize: 15, fontWeight: 700, cursor: "pointer" },
  chipBtn: { background: C.surface2, border: `1px solid ${C.border}`, color: C.sub, borderRadius: 20, padding: "5px 12px", fontSize: 12, cursor: "pointer" },
  filterBtn: { flex: 1, background: C.surface2, border: `1px solid ${C.border}`, color: C.sub, borderRadius: 8, padding: "7px 0", cursor: "pointer", fontWeight: 600, fontSize: 13 },
  filterBtnActive: { background: `${C.accent}30`, borderColor: C.accent, color: C.accent },
  txRow: { display: "flex", justifyContent: "space-between", alignItems: "flex-start", padding: "12px 0", borderBottom: `1px solid ${C.border}` },
  txLeft: { display: "flex", alignItems: "flex-start" },
  txCat: { margin: 0, fontWeight: 700, fontSize: 14 },
  txMeta: { margin: "3px 0 0", fontSize: 11, color: C.sub },
  txNote: { margin: "2px 0 0", fontSize: 11, color: C.yellow },
  txAmount: { fontWeight: 800, fontSize: 15 },
  delBtn: { background: "none", border: "none", cursor: "pointer", fontSize: 14, color: C.sub, marginTop: 4 },
  empty: { color: C.sub, textAlign: "center", padding: "32px 0", fontSize: 14 },
  createBox: { background: C.surface2, borderRadius: 12, padding: 14, marginBottom: 16 },
  budgetCard: { background: C.surface2, borderRadius: 14, padding: 16, marginBottom: 12 },
  budgetName: { margin: "0 0 4px", fontWeight: 800, fontSize: 16, cursor: "pointer" },
  budgetDate: { margin: "0 0 8px", fontSize: 12, color: C.sub },
  budgetBalance: { fontSize: 26, fontWeight: 900, color: C.green, margin: "4px 0 0" },
  fundBox: { background: C.bg, borderRadius: 10, padding: 12, marginTop: 12 },
  btnSmall: { background: C.surface, border: `1px solid ${C.border}`, color: C.text, borderRadius: 8, padding: "7px 14px", cursor: "pointer", fontWeight: 600, fontSize: 13 },
  modalOverlay: { position: "fixed", inset: 0, background: "rgba(0,0,0,.6)", display: "flex", alignItems: "flex-end", justifyContent: "center", zIndex: 500 },
  modalCard: { background: C.surface, borderRadius: "20px 20px 0 0", padding: "24px 20px", width: "100%", maxWidth: 480 },
  authWrap: { minHeight: "100vh", display: "flex", justifyContent: "center", alignItems: "center", background: C.bg, padding: 20 },
  authCard: { background: C.surface, borderRadius: 20, padding: "36px 28px", width: "100%", maxWidth: 380, boxShadow: "0 25px 50px rgba(0,0,0,.5)" },
  authLogo: { fontSize: 56, textAlign: "center", marginBottom: 4 },
  authTitle: { textAlign: "center", margin: 0, fontWeight: 900, letterSpacing: 3, color: C.text },
  authSub: { textAlign: "center", color: C.sub, marginTop: 6, marginBottom: 24, fontSize: 13 },
  authTabs: { display: "flex", background: C.surface2, borderRadius: 10, padding: 4, marginBottom: 20 },
  authTab: { flex: 1, background: "none", border: "none", color: C.sub, padding: "8px 0", borderRadius: 8, cursor: "pointer", fontWeight: 600, fontSize: 14 },
  authTabActive: { background: C.accent, color: "#fff" },
  authInput: { width: "100%", background: C.surface2, border: `1px solid ${C.border}`, color: C.text, borderRadius: 10, padding: "12px 14px", fontSize: 15, marginBottom: 12, boxSizing: "border-box", outline: "none" },
  authErr: { color: C.red, fontSize: 13, marginBottom: 8 },
  authBtn: { width: "100%", background: C.accent, color: "#fff", border: "none", borderRadius: 10, padding: "13px 0", fontSize: 16, fontWeight: 700, cursor: "pointer" },
};

const initState = () => ({ wallets: { cash: 0, bank: 0 }, transactions: [], budgets: [], recurring: [] });

function AuthScreen({ onLogin }) {
  const [mode, setMode] = useState("login");
  const [email, setEmail] = useState("");
  const [pass, setPass] = useState("");
  const [err, setErr] = useState("");

  const handle = () => {
    if (!email || !pass) return setErr("Vui lòng điền đầy đủ.");
    const key = `user_${email.toLowerCase()}`;
    if (mode === "register") {
      if (localStorage.getItem(key)) return setErr("Email đã tồn tại.");
      localStorage.setItem(key, JSON.stringify({ email, pass, data: initState() }));
      localStorage.setItem("session", email);
      onLogin(email, initState());
    } else {
      const u = JSON.parse(localStorage.getItem(key) || "null");
      if (!u || u.pass !== pass) return setErr("Sai email hoặc mật khẩu.");
      localStorage.setItem("session", email);
      onLogin(email, u.data || initState());
    }
  };

  return (
    <div style={S.authWrap}>
      <div style={S.authCard}>
        <div style={S.authLogo}>💳</div>
        <h1 style={S.authTitle}>VÍ CÁ NHÂN</h1>
        <p style={S.authSub}>Quản lý chi tiêu thông minh</p>
        <div style={S.authTabs}>
          {[["login","Đăng nhập"],["register","Đăng ký"]].map(([m,l]) => (
            <button key={m} onClick={() => setMode(m)} style={{ ...S.authTab, ...(mode===m ? S.authTabActive : {}) }}>{l}</button>
          ))}
        </div>
        <input style={S.authInput} placeholder="📧  Email" value={email} onChange={e => setEmail(e.target.value)} type="email" />
        <input style={S.authInput} placeholder="🔒  Mật khẩu" value={pass} onChange={e => setPass(e.target.value)} type="password" onKeyDown={e => e.key==="Enter" && handle()} />
        {err && <p style={S.authErr}>{err}</p>}
        <button style={S.authBtn} onClick={handle}>{mode==="login" ? "Đăng nhập" : "Tạo tài khoản"}</button>
      </div>
    </div>
  );
}

function Modal({ title, children, onClose }) {
  return (
    <div style={S.modalOverlay} onClick={onClose}>
      <div style={S.modalCard} onClick={e => e.stopPropagation()}>
        <div style={{ display:"flex", justifyContent:"space-between", marginBottom:16 }}>
          <h4 style={{ margin:0, fontWeight:700 }}>{title}</h4>
          <button onClick={onClose} style={{ background:"none", border:"none", fontSize:20, cursor:"pointer", color:C.text }}>×</button>
        </div>
        {children}
      </div>
    </div>
  );
}

function Block1({ total }) {
  return (
    <div style={S.block1}>
      <p style={S.block1Label}>TỔNG SỐ DƯ</p>
      <p style={S.block1Amount}>{fmt(total)}</p>
      <p style={S.block1Sub}>Tiền mặt + Tài khoản ngân hàng</p>
    </div>
  );
}

function Block2({ data, persist }) {
  const [editing, setEditing] = useState(null);
  const [val, setVal] = useState("");
  const wallets = [
    { key:"cash", icon:"💵", label:"Ví Tiền Mặt", color:"#10b981" },
    { key:"bank", icon:"🏦", label:"Ví Tài Khoản", color:"#3b82f6" },
  ];
  return (
    <div style={S.block}>
      <h3 style={S.blockTitle}>💼 Quản lý Ví</h3>
      <div style={S.walletGrid}>
        {wallets.map(w => (
          <div key={w.key} style={{ ...S.walletCard, borderColor:w.color+"40", background:w.color+"10" }}>
            <span style={{ fontSize:28 }}>{w.icon}</span>
            <p style={{ ...S.walletLabel, color:w.color }}>{w.label}</p>
            <p style={S.walletAmount}>{fmt(data.wallets[w.key])}</p>
            <button style={{ ...S.editBtn, color:w.color, borderColor:w.color+"60" }} onClick={() => { setEditing(w.key); setVal(String(data.wallets[w.key]||0)); }}>✏️ Sửa</button>
          </div>
        ))}
      </div>
      {editing && (
        <Modal title="Chỉnh số dư" onClose={() => setEditing(null)}>
          <input style={S.input} type="number" value={val} onChange={e => setVal(e.target.value)} autoFocus />
          <button style={S.btnPrimary} onClick={() => { persist({ ...data, wallets: { ...data.wallets, [editing]: parseFloat(val)||0 } }); setEditing(null); }}>💾 Lưu</button>
        </Modal>
      )}
    </div>
  );
}

function Block3({ data, persist }) {
  const [type, setType] = useState("expense");
  const [amount, setAmount] = useState("");
  const [category, setCategory] = useState(CATEGORIES.expense[0]);
  const [source, setSource] = useState("cash");
  const [datetime, setDatetime] = useState(nowISO());
  const [recurring, setRecurring] = useState(false);
  const [note, setNote] = useState("");
  const [saved, setSaved] = useState(false);

  useEffect(() => { setCategory(CATEGORIES[type][0]); }, [type]);
  useEffect(() => { const t = setInterval(() => setDatetime(nowISO()), 60000); return () => clearInterval(t); }, []);

  const handleSave = () => {
    const num = parseFloat(amount);
    if (!num || num <= 0) return alert("Nhập số tiền hợp lệ.");
    const tx = { id:uid(), type, amount:num, category, source, datetime, note, recurring };
    const delta = type==="income" ? num : -num;
    const newWallets = { ...data.wallets };
    if (source==="cash") newWallets.cash = (newWallets.cash||0) + delta;
    else newWallets.bank = (newWallets.bank||0) + delta;
    const newRecurring = recurring ? [...(data.recurring||[]), { id:uid(), type, amount:num, category, source, note, label:`${category} - ${fmt(num)}` }] : data.recurring;
    persist({ ...data, wallets:newWallets, transactions:[tx,...data.transactions], recurring:newRecurring });
    setAmount(""); setNote(""); setRecurring(false); setDatetime(nowISO());
    setSaved(true); setTimeout(() => setSaved(false), 1500);
  };

  return (
    <div style={S.block}>
      <h3 style={S.blockTitle}>➕ Thêm Giao Dịch</h3>
      {data.recurring?.length > 0 && (
        <div style={{ marginBottom:12 }}>
          <p style={S.label}>⚡ Mẫu định kỳ:</p>
          <div style={{ display:"flex", flexWrap:"wrap", gap:6 }}>
            {data.recurring.map(r => (
              <button key={r.id} style={S.chipBtn} onClick={() => { setType(r.type); setAmount(String(r.amount)); setCategory(r.category); setSource(r.source); setNote(r.note||""); }}>{r.label}</button>
            ))}
          </div>
        </div>
      )}
      <div style={S.typeToggle}>
        <button style={{ ...S.typeBtn, ...(type==="expense" ? S.typeBtnExpense : {}) }} onClick={() => setType("expense")}>💸 Chi tiêu</button>
        <button style={{ ...S.typeBtn, ...(type==="income" ? S.typeBtnIncome : {}) }} onClick={() => setType("income")}>💰 Thu nhập</button>
      </div>
      <p style={S.label}>Số tiền (VND)</p>
      <input style={S.input} type="number" placeholder="0" value={amount} onChange={e => setAmount(e.target.value)} />
      <p style={S.label}>Danh mục</p>
      <select style={S.select} value={category} onChange={e => setCategory(e.target.value)}>
        {CATEGORIES[type].map(c => <option key={c}>{c}</option>)}
      </select>
      <p style={S.label}>Nguồn tiền</p>
      <div style={S.sourceRow}>
        {[{key:"cash",label:"💵 Tiền mặt"},{key:"bank",label:"🏦 Tài khoản"}].map(s => (
          <button key={s.key} style={{ ...S.sourceBtn, ...(source===s.key ? S.sourceBtnActive : {}) }} onClick={() => setSource(s.key)}>{s.label}</button>
        ))}
      </div>
      <p style={S.label}>Thời gian</p>
      <input style={S.input} type="datetime-local" value={datetime} onChange={e => setDatetime(e.target.value)} />
      <p style={S.label}>Ghi chú</p>
      <input style={S.input} placeholder="Ghi chú..." value={note} onChange={e => setNote(e.target.value)} />
      <label style={S.checkRow}>
        <input type="checkbox" checked={recurring} onChange={e => setRecurring(e.target.checked)} style={{ width:16, height:16 }} />
        <span style={{ marginLeft:8 }}>📌 Ghi nhớ định kỳ</span>
      </label>
      <button style={{ ...S.btnPrimary, background:type==="expense"?"#ef4444":"#10b981" }} onClick={handleSave}>
        {saved ? "✅ Đã lưu!" : `💾 Lưu ${type==="expense"?"(-)":"(+)"}`}
      </button>
    </div>
  );
}

function HistoryTab({ data, persist }) {
  const [filter, setFilter] = useState("all");
  const txs = data.transactions.filter(t => filter==="all" || t.type===filter);
  const handleDelete = (id) => {
    if (!window.confirm("Xoá giao dịch này?")) return;
    const tx = data.transactions.find(t => t.id===id);
    const newWallets = { ...data.wallets };
    if (tx) {
      const delta = tx.type==="income" ? -tx.amount : tx.amount;
      if (tx.source==="cash") newWallets.cash = (newWallets.cash||0) + delta;
      else newWallets.bank = (newWallets.bank||0) + delta;
    }
    persist({ ...data, wallets:newWallets, transactions:data.transactions.filter(t => t.id!==id) });
  };
  return (
    <div style={S.block}>
      <h3 style={S.blockTitle}>📋 Sổ Giao Dịch</h3>
      <div style={{ display:"flex", gap:8, marginBottom:16 }}>
        {[["all","Tất cả"],["expense","Chi tiêu"],["income","Thu nhập"]].map(([k,l]) => (
          <button key={k} onClick={() => setFilter(k)} style={{ ...S.filterBtn, ...(filter===k ? S.filterBtnActive : {}) }}>{l}</button>
        ))}
      </div>
      {txs.length===0 ? <p style={S.empty}>Chưa có giao dịch nào.</p> : txs.map(tx => (
        <div key={tx.id} style={S.txRow}>
          <div style={S.txLeft}>
            <span style={{ fontSize:22 }}>{tx.category?.split(" ")[0]}</span>
            <div style={{ marginLeft:10 }}>
              <p style={S.txCat}>{tx.category}</p>
              <p style={S.txMeta}>{fmtDT(tx.datetime)} · {tx.source==="cash"?"💵 Tiền mặt":"🏦 Tài khoản"}</p>
              {tx.note && <p style={S.txNote}>{tx.note}</p>}
            </div>
          </div>
          <div style={{ display:"flex", flexDirection:"column", alignItems:"flex-end" }}>
            <span style={{ ...S.txAmount, color:tx.type==="income"?"#10b981":"#ef4444" }}>
              {tx.type==="income"?"+":"-"}{fmt(tx.amount)}
            </span>
            <button style={S.delBtn} onClick={() => handleDelete(tx.id)}>🗑</button>
          </div>
        </div>
      ))}
    </div>
  );
}

function BudgetName({ name, onRename }) {
  const [editing, setEditing] = useState(false);
  const [val, setVal] = useState(name);
  return editing
    ? <input style={{ ...S.input, marginBottom:4 }} value={val} onChange={e => setVal(e.target.value)} onBlur={() => { onRename(val); setEditing(false); }} onKeyDown={e => e.key==="Enter" && (onRename(val), setEditing(false))} autoFocus />
    : <p style={S.budgetName} onClick={() => setEditing(true)}>{name} <span style={{ fontSize:12, color:"#9ca3af" }}>✏️</span></p>;
}

function BudgetTab({ data, persist, total }) {
  const [showCreate, setShowCreate] = useState(false);
  const [bName, setBName] = useState("");
  const [bFrom, setBFrom] = useState(new Date().toISOString().slice(0,10));
  const [bTo, setBTo] = useState("");
  const [fundId, setFundId] = useState(null);
  const [fundMode, setFundMode] = useState("deposit");
  const [fundAmt, setFundAmt] = useState("");

  const createBudget = () => {
    if (!bName.trim()) return alert("Nhập tên ngân sách.");
    persist({ ...data, budgets:[...(data.budgets||[]), { id:uid(), name:bName, from:bFrom, to:bTo, balance:0 }] });
    setBName(""); setBTo(""); setShowCreate(false);
  };

  const handleFund = () => {
    const amt = parseFloat(fundAmt);
    if (!amt || amt<=0) return alert("Nhập số tiền hợp lệ.");
    const budget = data.budgets.find(b => b.id===fundId);
    if (!budget) return;
    if (fundMode==="deposit") {
      if (amt > total) return alert("Số dư ví tổng không đủ.");
      let rem = amt, newCash = data.wallets.cash||0, newBank = data.wallets.bank||0;
      if (rem <= newCash) { newCash -= rem; } else { rem -= newCash; newCash = 0; newBank -= rem; }
      persist({ ...data, wallets:{ cash:newCash, bank:newBank }, budgets:data.budgets.map(b => b.id===fundId ? { ...b, balance:b.balance+amt } : b) });
    } else {
      if (amt > budget.balance) return alert("Ngân sách không đủ.");
      persist({ ...data, wallets:{ ...data.wallets, cash:(data.wallets.cash||0)+amt }, budgets:data.budgets.map(b => b.id===fundId ? { ...b, balance:b.balance-amt } : b) });
    }
    setFundAmt(""); setFundId(null);
  };

  return (
    <div style={S.block}>
      <div style={{ display:"flex", justifyContent:"space-between", alignItems:"center", marginBottom:16 }}>
        <h3 style={{ ...S.blockTitle, margin:0 }}>🎯 Ngân Sách</h3>
        <button style={S.btnSmall} onClick={() => setShowCreate(!showCreate)}>+ Tạo mới</button>
      </div>
      {showCreate && (
        <div style={S.createBox}>
          <input style={S.input} placeholder="Tên ngân sách..." value={bName} onChange={e => setBName(e.target.value)} />
          <div style={{ display:"flex", gap:8 }}>
            <div style={{ flex:1 }}><p style={S.label}>Từ ngày</p><input style={S.input} type="date" value={bFrom} onChange={e => setBFrom(e.target.value)} /></div>
            <div style={{ flex:1 }}><p style={S.label}>Đến ngày</p><input style={S.input} type="date" value={bTo} onChange={e => setBTo(e.target.value)} /></div>
          </div>
          <button style={S.btnPrimary} onClick={createBudget}>✅ Tạo</button>
        </div>
      )}
      {(!data.budgets||data.budgets.length===0) ? <p style={S.empty}>Chưa có ngân sách nào.</p> : data.budgets.map(b => (
        <div key={b.id} style={S.budgetCard}>
          <BudgetName name={b.name} onRename={n => persist({ ...data, budgets:data.budgets.map(x => x.id===b.id ? { ...x, name:n } : x) })} />
          {(b.from||b.to) && <p style={S.budgetDate}>📅 {b.from} → {b.to||"..."}</p>}
          <p style={S.budgetBalance}>{fmt(b.balance)}</p>
          <div style={{ display:"flex", gap:8, marginTop:8 }}>
            <button style={{ ...S.btnSmall, background:"#10b981", color:"#fff" }} onClick={() => { setFundId(b.id); setFundMode("deposit"); setFundAmt(""); }}>⬇️ Nạp</button>
            <button style={{ ...S.btnSmall, background:"#f59e0b", color:"#fff" }} onClick={() => { setFundId(b.id); setFundMode("withdraw"); setFundAmt(""); }}>⬆️ Rút</button>
            <button style={{ ...S.btnSmall, background:"#ef4444", color:"#fff" }} onClick={() => { if(window.confirm("Xoá?")) persist({ ...data, budgets:data.budgets.filter(x => x.id!==b.id) }); }}>🗑</button>
          </div>
          {fundId===b.id && (
            <div style={S.fundBox}>
              <p style={S.label}>{fundMode==="deposit"?"⬇️ Nạp từ Ví Tổng":"⬆️ Rút về Tiền mặt"}</p>
              <input style={S.input} type="number" placeholder="Số tiền..." value={fundAmt} onChange={e => setFundAmt(e.target.value)} />
              <div style={{ display:"flex", gap:8 }}>
                <button style={S.btnPrimary} onClick={handleFund}>✅ Xác nhận</button>
                <button style={{ ...S.btnPrimary, background:"#6b7280" }} onClick={() => setFundId(null)}>Huỷ</button>
              </div>
            </div>
          )}
        </div>
      ))}
    </div>
  );
}

export default function App() {
  const [user, setUser] = useState(null);
  const [data, setData] = useState(null);
  const [tab, setTab] = useState("home");

  useEffect(() => {
    const email = localStorage.getItem("session");
    if (email) {
      const u = JSON.parse(localStorage.getItem(`user_${email}`) || "null");
      if (u) { setUser(email); setData(u.data || initState()); }
    }
  }, []);

  const persist = useCallback((newData) => {
    setData(newData);
    const u = JSON.parse(localStorage.getItem(`user_${user}`) || "{}");
    localStorage.setItem(`user_${user}`, JSON.stringify({ ...u, data: newData }));
  }, [user]);

  const logout = () => { localStorage.removeItem("session"); setUser(null); setData(null); };

  if (!user) return <AuthScreen onLogin={(email, d) => { setUser(email); setData(d); }} />;

  const total = (data.wallets.cash||0) + (data.wallets.bank||0);

  return (
    <div style={S.app}>
      <header style={S.header}>
        <span style={S.headerLogo}>💳 VÍ CÁ NHÂN</span>
        <button onClick={logout} style={S.logoutBtn}>Đăng xuất</button>
      </header>
      <div style={{ paddingBottom: 16 }}>
        {tab==="home" && <><Block1 total={total} /><Block2 data={data} persist={persist} /><Block3 data={data} persist={persist} /></>}
        {tab==="history" && <HistoryTab data={data} persist={persist} />}
        {tab==="budget" && <BudgetTab data={data} persist={persist} total={total} />}
      </div>
      <nav style={S.nav}>
        {[{id:"home",icon:"🏠",label:"Trang chủ"},{id:"history",icon:"📋",label:"Sổ GD"},{id:"budget",icon:"🎯",label:"Ngân sách"}].map(t => (
          <button key={t.id} onClick={() => setTab(t.id)} style={{ ...S.navBtn, ...(tab===t.id ? S.navBtnActive : {}) }}>
            <span style={{ fontSize:22 }}>{t.icon}</span>
            <span style={{ fontSize:11, marginTop:2 }}>{t.label}</span>
          </button>
        ))}
      </nav>
    </div>
  );
}
