# Nhat ky thay doi ma nguon ngay 25-12-2026


## 04:39 - bien dich thanh cong (kiem tra bang mcs/mono tren Linux; NC_Tool.exe chua build lai)
```diff
--- Core.cs
+         // Lo o khoa co canh thang (ca 26-077403): dung 2 nhom cung loi (moi nhom cung tam, cung ban kinh) noi bang 2 canh thang.
+         // Xu ly nhu lo dai: chieu dai = tam-tam hai nhom cung (joint khi >= 10)
+         static bool KeyholeCC(List<Seg> loop, out double cc)
+         {
+             cc = 0; int n = loop.Count; if (n < 4) return false;
+             Func<Seg, Seg, bool> cont = (a, b) => a.T == 'A' && b.T == 'A' && a.Ccw == b.Ccw && Dist(a.C, b.C) < 1e-3 && Math.Abs(a.R - b.R) < 1e-3;
+             int start = -1;
+             for (int i = 0; i < n; i++) if (!cont(loop[(i + n - 1) % n], loop[i])) { start = i; break; }
+             if (start < 0) return false;
+             var groups = new List<List<Seg>>();
+             for (int k = 0; k < n; k++)
+             {
+                 Seg g = loop[(start + k) % n];
+                 if (groups.Count > 0 && cont(groups[groups.Count - 1][groups[groups.Count - 1].Count - 1], g)) groups[groups.Count - 1].Add(g);
+                 else groups.Add(new List<Seg> { g });
+             }
+             if (groups.Count != 4) return false;
+             Func<List<Seg>, bool> isArc = gr => gr[0].T == 'A' && gr[0].Ccw;
+             Func<List<Seg>, bool> isLine = gr => gr.Count == 1 && gr[0].T == 'L';
+             int c0 = (isArc(groups[0]) && isArc(groups[2]) && isLine(groups[1]) && isLine(groups[3])) ? 0
+                    : ((isArc(groups[1]) && isArc(groups[3]) && isLine(groups[0]) && isLine(groups[2])) ? 1 : -1);
+             if (c0 < 0) return false;
+             cc = Dist(groups[c0][0].C, groups[c0 + 2][0].C); return true;
+         }
+ 
+                     else if (KeyholeCC(ccw, out cc)) hasJ = cc >= 10 - 1e-9;   // lo o khoa co canh thang: tam-tam >= 10 moi co joint (ca 26-077403)
+                 if (!hasJ && sel.Tier < 10)
+                 {
+                     // lo khong joint co phan nho (vd ranh dung): diem vao uu tien cach bien dang khac < 3 mm thi chuyen sang phan nho cung ban kinh con lai du 3 mm (ca 26-077091)
+                     if (MinDist(contours, L, sel.Pt) < 3 - 1e-6)
+                     {
+                         var alt = cands.Where(cd => cd.Tier == sel.Tier && cd != sel && MinDist(contours, L, cd.Pt) >= 3 - 1e-6).FirstOrDefault();
+                         if (alt != null) { sel = alt; warnings.Add("Đã đổi điểm vào lỗ về (" + Fmt(sel.Pt[0]) + ", " + Fmt(sel.Pt[1]) + ") vì đầu ưu tiên cách biên dạng khác < 3 mm"); }
+                     }
+                 }
-                         double[] exDir = null;
-                         if (ExtendOut(e, sg, 3) != null) { var tg = TanAt(ChainOpenFrom(L, e)[0], false); exDir = Pt(e[0] - 3 * tg[0], e[1] - 3 * tg[1]); }
-                         return new { e, ext = exDir };
+                         double[] exDir = null; bool touch = false;
+                         if (ExtendOut(e, sg, 3) != null)
+                         {
+                             touch = true;
+                             var tg = TanAt(ChainOpenFrom(L, e)[0], false); exDir = Pt(e[0] - 3 * tg[0], e[1] - 3 * tg[1]);
+                             // diem keo dai nam tren hoac trong bien ngoai (kegaki tiep tuyen voi canh bien, vd ca 26-079864): khong keo dai, duc ngay tai dau cham bien
+                             if (Inside(exDir, sg) || sg.Min(g => DistToSeg(g, exDir)) <= 0.01) exDir = null;
+                         }
+                         return new { e, ext = exDir, touch };
-                     var touching = cands.Where(c => c.ext != null).ToList();
+                     var touching = cands.Where(c => c.touch).ToList();
```


## 04:47 - bien dich thanh cong (mcs/mono; NC_Tool.exe chua build lai)
```diff
- -- Core.cs
-            foreach (var L in A.Opens) { slitLoops.Add(L); warnings.Add("Có đường hở Layer 0 by layer: xử lý như khe cắt (M98P9010)"); }
+             if (A.Opens.Count > 0)   // duong ho by layer khong co quy tac (chi xanh la = khe cat, do = kegaki): bao loi, khong tao NC
+                 throw new NCError("Có đường hở Layer 0 by layer (không phải màu xanh lá hoặc đỏ) tại " + string.Join(", ", A.Opens.SelectMany(L => Endpoints(L)).Take(6).Select(q => "(" + Fmt(q[0]) + ", " + Fmt(q[1]) + ")")) + ". Hãy nối kín hoặc đổi màu.");
-                 if (outs.Count != 1) warnings.Add("Khe cắt có " + (outs.Count == 0 ? "cả 2 đầu nằm trong" : "cả 2 đầu nằm ngoài") + " chi tiết: chọn đầu " + Fmt(ends[0][0]) + "," + Fmt(ends[0][1]) + " để đục, hãy kiểm tra");
+                 if (outs.Count != 1)   // khong xac dinh duoc dau duc (muc 4.2.1 chi noi dau khong nam trong vat lieu): bao loi, khong tao NC
+                     throw new NCError("Khe cắt có " + (outs.Count == 0 ? "cả 2 đầu nằm trong vật liệu" : "cả 2 đầu nằm ngoài vật liệu hoặc trong lỗ") + " nên không xác định được đầu đục: (" + Fmt(ends[0][0]) + ", " + Fmt(ends[0][1]) + ") và (" + Fmt(ends[1][0]) + ", " + Fmt(ends[1][1]) + "). Hãy sửa khe cắt.");
-                                 warnings.Add("Phﾃｴi g蘯ｧn trﾃｲn (cﾃ｡c cung R" + Fmt(la.R) + " cﾃｹng tﾃ｢m khung bao): ﾄ黛ｻ･c t蘯｡i gﾃｳc 225ﾂｰ c盻ｧa cung, hﾆｰ盻嬾g ra ngoﾃi");
+                                 warnings.Add("Phôi gần tròn (các cung R" + Fmt(la.R) + " cùng tâm khung bao): đục tại góc 225° của cung, hướng ra ngoài");
- -- Excel.cs
+        public Dictionary<string, string> Bad = new Dictionary<string, string>();   // ma (Norm) -> ly do: dong Excel khong hop le hoac lap ma khac thong so; mã nay phai bao loi, khong chuyen doi
-                     T.Warnings.Add("Dòng " + (r + 1) + " (" + code + "): độ dày '" + cell(cThk) + "' không hợp lệ, bỏ qua");
+                     string m1 = "Dòng " + (r + 1) + " (" + code + "): độ dày '" + cell(cThk) + "' không hợp lệ";
+                     T.Warnings.Add(m1 + ", mã này không chuyển đổi được"); if (code != "") T.Bad[Norm(code)] = "Excel " + m1;
-                 if (g == null) { T.Warnings.Add("Dòng " + (r + 1) + " (" + code + "): vật liệu '" + mat + "' không nhận dạng được, bỏ qua"); continue; }
+                 if (g == null)
+                 {
+                     string m2 = "Dòng " + (r + 1) + " (" + code + "): vật liệu '" + mat + "' không nhận dạng được";
+                     T.Warnings.Add(m2 + ", mã này không chuyển đổi được"); if (code != "") T.Bad[Norm(code)] = "Excel " + m2;
+                     continue;
+                 }
-                 if (!seen.Add(Norm(code))) T.Warnings.Add("Mã " + code + " bị lặp trong Excel: dùng dòng đầu tiên");
+                 if (!seen.Add(Norm(code)))
+                 {
+                     var first = T.Rows.FirstOrDefault(x => Norm(x.Code) == Norm(code));
+                     string cu = cCus >= 0 ? cell(cCus) : "";
+                     if (first != null && (first.Group != g || Math.Abs(first.Thick - t) > 1e-9 || (first.Customer ?? "") != cu))
+                     {
+                         string m3 = "Mã " + code + " bị lặp trong Excel (dòng " + first.Line + " và dòng " + (r + 1) + ") với vật liệu, độ dày hoặc khách hàng khác nhau";
+                         T.Warnings.Add(m3 + ", mã này không chuyển đổi được"); T.Bad[Norm(code)] = m3;
+                     }
+                     else T.Warnings.Add("Mã " + code + " bị lặp trong Excel (cùng thông số): dùng dòng đầu tiên");
+                 }
+         // Ly do mã (ten file DXF) khong duoc chuyen doi vi dong Excel khong hop le / lap ma khac thong so; null neu khong co van de
+         public string BadReason(string baseName)
+         {
+             string b = Norm(baseName);
+             string r;
+             if (Bad.TryGetValue(b, out r)) return r;
+             if (Find(baseName) != null) return null;
+             var k = Bad.Keys.Where(x => b.StartsWith(x) || b.Contains(x)).OrderByDescending(x => x.Length).FirstOrDefault();
+             return k == null ? null : Bad[k];
+         }
+ 
- -- Program.cs
-            try { f.Error = null; f.Result = Core.Generate(f.Prims, f.Base, f.Row.Group, f.Row.Thick, f.Row.Customer); }
+             try
+             {
+                 f.Error = null;
+                 string bad = (!f.Override && table != null) ? table.BadReason(f.Base) : null;   // dong Excel cua ma nay sai: bao loi, khong chuyen doi (tru khi nguoi dung chinh tay)
+                 if (bad != null) throw new NCError(bad);
+                 f.Result = Core.Generate(f.Prims, f.Base, f.Row.Group, f.Row.Thick, f.Row.Customer);
+             }
-                         var row = MatTable.Load(args[3]).Find(bn);
+                         var tbl = MatTable.Load(args[3]); string badRow = tbl.BadReason(bn);
+                         if (badRow != null) throw new NCError(badRow);
+                         var row = tbl.Find(bn);
```


## 04:53 - bien dich thanh cong (mcs/mono; NC_Tool.exe chua build lai)
```diff
--- Core.cs
+             {   // Quan he hinh hoc giua cac bien dang chua co quy tac: bao loi, khong tao NC (muc 1.11)
+                 //  - lo nam ngoai hoac cat bien ngoai; lo nam trong lo khac (dao vat lieu); hai lo cat nhau
+                 Func<double[], string> ori = q => "(" + Fmt(q[0] - chShift[0]) + ", " + Fmt(q[1] - chShift[1]) + ")";
+                 Func<Contour, List<double[]>> smp = k =>
+                 {
+                     var l = new List<double[]>();
+                     if (k.IsCircle) { for (int q = 0; q < 8; q++) l.Add(Pt(k.C[0] + k.R * Math.Cos(q * Math.PI / 4), k.C[1] + k.R * Math.Sin(q * Math.PI / 4))); return l; }
+                     foreach (var g in k.Loop)
+                     {
+                         if (g.T == 'A') { var ap = ArcPoints(g, 8); ap.RemoveAt(ap.Count - 1); l.AddRange(ap); }
+                         else { l.Add(g.P); l.Add(Pt((g.P[0] + g.Q[0]) / 2, (g.P[1] + g.Q[1]) / 2)); }
+                     }
+                     if (l.Count > 48) { int st = (int)Math.Ceiling(l.Count / 48.0); l = l.Where((q, i) => i % st == 0).ToList(); }
+                     return l;
+                 };
+                 Func<double[], Contour, int> rel = (q, k) =>   // 1 = trong, -1 = ngoai, 0 = tren bien (sai so 0.01 mm)
+                 {
+                     if (k.IsCircle) { double dc = Dist(q, k.C) - k.R; return dc < -0.01 ? 1 : (dc > 0.01 ? -1 : 0); }
+                     double dd = k.Loop.Min(g => DistToSeg(g, q)); if (dd <= 0.01) return 0;
+                     return Inside(q, k.Loop) ? 1 : -1;
+                 };
+                 var smps = contours.Select(k => smp(k)).ToList();
+                 for (int ia = 1; ia < contours.Count; ia++)
+                 {
+                     var bad = smps[ia].FirstOrDefault(q => rel(q, contours[0]) < 0);
+                     if (bad != null) throw new NCError("Có biên dạng (lỗ hoặc vòng kín) nằm ngoài hoặc cắt biên ngoài, gần điểm " + ori(bad) + ". Chưa có quy tắc cho trường hợp này, hãy sửa DXF.");
+                     for (int ib = 1; ib < contours.Count; ib++)
+                     {
+                         if (ib == ia) continue;
+                         int nin = 0, nout = 0; double[] pin = null;
+                         foreach (var q in smps[ia]) { int r1 = rel(q, contours[ib]); if (r1 > 0) { nin++; if (pin == null) pin = q; } else if (r1 < 0) nout++; }
+                         if (nin > 0 && nout > 0) { if (ia < ib) throw new NCError("Hai lỗ cắt nhau, gần điểm " + ori(pin) + ". Chưa có quy tắc cho trường hợp này, hãy sửa DXF."); }
+                         else if (nin > 0) throw new NCError("Có biên dạng nằm trong một lỗ khác (đảo vật liệu trong lỗ), gần điểm " + ori(pin) + ". Chưa có quy tắc cho trường hợp này, hãy sửa DXF.");
+                     }
+                 }
+             }
+                 if (!cands.Any(cd => cd.Tier < 11))   // khong co phan nho, tam giac, lo nghieng, cung lom: chi con lo chu nhat / da giac song song truc (muc 4.3.4)
+                 {
+                     var lnsH = ccw.Where(x => x.T == 'L').ToList();
+                     if (!(lnsH.Count >= 4 && lnsH.All(x => Math.Abs(x.P[0] - x.Q[0]) < 1e-3 || Math.Abs(x.P[1] - x.Q[1]) < 1e-3) && ccw.Where(x => x.T == 'A').All(x => x.Ccw)))
+                     {
+                         var bh0 = LoopBBox(ccw);
+                         throw new NCError("Lỗ có hình dạng chưa có quy tắc điểm vào, tại khoảng (" + Fmt((bh0.X0 + bh0.X1) / 2 - chShift[0]) + ", " + Fmt((bh0.Y0 + bh0.Y1) / 2 - chShift[1]) + "): " + lnsH.Count + " đoạn thẳng, " + ccw.Count(x => x.T == 'A') + " cung. Hãy báo để thêm quy tắc.");
+                     }
+                 }
```


## 04:58 - bien dich thanh cong (mcs/mono; NC_Tool.exe chua build lai)
```diff
--- Core.cs
+         // Doi tuong chong len nhau (khong co quy tac): doan thang cung duong, cung tren cung duong tron, vong tron trung, diem trung.
+         // Dung sai 0.01 mm; cham nhau o mot diem (dau noi dau) khong tinh. Toa do theo DXF goc.
+         static string ColVN(string c) { return c == "red" ? "đỏ" : c == "green" ? "xanh lá" : "by layer"; }
+         static List<string> FindOverlaps(Prims P)
+         {
+             const double tol = 0.01;
+             var res = new List<string>();
+             Func<double[], string> at = q => "(" + Fmt(q[0]) + ", " + Fmt(q[1]) + ")";
+             // doan thang: quet theo x
+             var ls = P.Segs.Where(g => g.T == 'L' && Dist(g.P, g.Q) > tol).ToList();
+             var ord = ls.OrderBy(g => Math.Min(g.P[0], g.Q[0])).ToList();
+             for (int i = 0; i < ord.Count; i++)
+             {
+                 Seg a = ord[i]; double la = Dist(a.P, a.Q), ux = (a.Q[0] - a.P[0]) / la, uy = (a.Q[1] - a.P[1]) / la, amax = Math.Max(a.P[0], a.Q[0]);
+                 for (int j = i + 1; j < ord.Count; j++)
+                 {
+                     Seg b = ord[j];
+                     if (Math.Min(b.P[0], b.Q[0]) > amax + tol) break;
+                     double d1 = ux * (b.P[1] - a.P[1]) - uy * (b.P[0] - a.P[0]), d2 = ux * (b.Q[1] - a.P[1]) - uy * (b.Q[0] - a.P[0]);
+                     if (Math.Abs(d1) > tol || Math.Abs(d2) > tol) continue;
+                     double t1 = ux * (b.P[0] - a.P[0]) + uy * (b.P[1] - a.P[1]), t2 = ux * (b.Q[0] - a.P[0]) + uy * (b.Q[1] - a.P[1]);
+                     double lo = Math.Max(0, Math.Min(t1, t2)), hi = Math.Min(la, Math.Max(t1, t2));
+                     if (hi - lo > tol) res.Add("LINE (" + ColVN(a.Col) + ") chồng LINE (" + ColVN(b.Col) + ") dài " + Fmt(hi - lo) + " mm, gần " + at(Pt(a.P[0] + ux * (lo + hi) / 2, a.P[1] + uy * (lo + hi) / 2)));
+                 }
+             }
+             // cung va vong tron: khoang goc [lo, lo + sw] tren cung mot duong tron
+             var arcs = new List<double[]>(); var info = new List<string>();   // cx, cy, r, lo, sw
+             foreach (var g in P.Segs.Where(g => g.T == 'A'))
+             {
+                 double a0 = Math.Atan2(g.P[1] - g.C[1], g.P[0] - g.C[0]);
+                 arcs.Add(new[] { g.C[0], g.C[1], g.R, g.Ccw ? a0 : a0 - g.Sweep, g.Sweep }); info.Add("ARC (" + ColVN(g.Col) + ")");
+             }
+             foreach (var c in P.Circles) { arcs.Add(new[] { c.Cx, c.Cy, c.R, 0, TAU }); info.Add("CIRCLE (" + ColVN(c.Col) + ")"); }
+             for (int i = 0; i < arcs.Count; i++)
+                 for (int j = i + 1; j < arcs.Count; j++)
+                 {
+                     double[] u = arcs[i], v = arcs[j];
+                     if (Math.Abs(u[0] - v[0]) > tol || Math.Abs(u[1] - v[1]) > tol || Math.Abs(u[2] - v[2]) > tol) continue;
+                     double best = 0, bmid = 0;
+                     for (int k = -1; k <= 1; k++)
+                     {
+                         double lo = Math.Max(u[3], v[3] + k * TAU), hi = Math.Min(u[3] + u[4], v[3] + k * TAU + v[4]);
+                         if (hi - lo > best) { best = hi - lo; bmid = (hi + lo) / 2; }
+                     }
+                     if (best * u[2] > tol) res.Add(info[i] + " chồng " + info[j] + " dài " + Fmt(best * u[2]) + " mm, gần " + at(Pt(u[0] + u[2] * Math.Cos(bmid), u[1] + u[2] * Math.Sin(bmid))));
+                 }
+             // diem trung (tru diem J / LJ, theo quy tac 4.5.5 co the trung nhau)
+             var mk = new List<double[]>(P.Js); mk.AddRange(P.Marks.Values);
+             var pts = P.Points.Where(q => !mk.Any(m => Dist(m, Pt(q.X, q.Y)) < 1e-3)).ToList();
+             for (int i = 0; i < pts.Count; i++)
+                 for (int j = i + 1; j < pts.Count; j++)
+                     if (Dist(Pt(pts[i].X, pts[i].Y), Pt(pts[j].X, pts[j].Y)) < tol) res.Add("POINT (" + ColVN(pts[i].Col) + ") trùng POINT (" + ColVN(pts[j].Col) + ") tại " + at(Pt(pts[i].X, pts[i].Y)));
+             return res;
+         }
+ 
+             {   // doi tuong chong len nhau: bao loi, khong tao NC (muc 1.11)
+                 var ovl = FindOverlaps(prims0);
+                 if (ovl.Count > 0) throw new NCError("Có " + ovl.Count + " chỗ đối tượng chồng lên nhau: " + string.Join("; ", ovl.Take(5)) + (ovl.Count > 5 ? "; ..." : "") + ". Hãy xóa đối tượng thừa trong DXF.");
+             }
-             if (Math.Abs(chShift[0]) > 1e-2 || Math.Abs(chShift[1]) > 1e-2)
-                 warnings.Add("Đã dời gốc tọa độ (" + Fmt(chShift[0]) + ", " + Fmt(chShift[1]) + ") để phôi nằm sát Ox/Oy");
+             if (Math.Abs(chShift[0]) > 1e-2 || Math.Abs(chShift[1]) > 1e-2)   // hinh khong dat tai goc toa do: bao loi, khong tu doi goc (muc 1.11)
+                 throw new NCError("Hình không đặt tại gốc tọa độ: góc dưới trái của phôi đang ở (" + Fmt(-chShift[0]) + ", " + Fmt(-chShift[1]) + "), cần ở (0, 0). Hãy dời hình về gốc trong DXF.");
```


## 05:01 - bien dich thanh cong (mcs/mono; NC_Tool.exe chua build lai)
```diff
--- Core.cs
+         // ---------- Doi chieu NC voi DXF (muc 1.12) ----------
+         // Chi muc luoi de hoi "diem p co nam trong tol cua doan nao khong" nhanh
+         class GeoIndex
+         {
+             const double CS = 10; Dictionary<long, List<Seg>> g = new Dictionary<long, List<Seg>>();
+             static long K(int cx, int cy) { return ((long)cx << 32) ^ (uint)cy; }
+             public GeoIndex(List<Seg> segs)
+             {
+                 foreach (var sg in segs)
+                 {
+                     double len = sg.T == 'L' ? Dist(sg.P, sg.Q) : sg.R * sg.Sweep;
+                     int n = Math.Max(1, (int)Math.Ceiling(len / (CS / 2)));
+                     var keys = new HashSet<long>();
+                     for (int i = 0; i <= n; i++)
+                     {
+                         double[] q = SegAt(sg, (double)i / n);
+                         int cx = (int)Math.Floor(q[0] / CS), cy = (int)Math.Floor(q[1] / CS);
+                         for (int dx = -1; dx <= 1; dx++) for (int dy = -1; dy <= 1; dy++) keys.Add(K(cx + dx, cy + dy));
+                     }
+                     foreach (long k in keys) { List<Seg> l; if (!g.TryGetValue(k, out l)) g[k] = l = new List<Seg>(); l.Add(sg); }
+                 }
+             }
+             public bool Near(double[] p, double tol)
+             {
+                 List<Seg> l;
+                 if (!g.TryGetValue(K((int)Math.Floor(p[0] / CS), (int)Math.Floor(p[1] / CS)), out l)) return false;
+                 foreach (var sg in l) if (DistToSeg(sg, p) <= tol) return true;
+                 return false;
+             }
+         }
+         static double[] SegAt(Seg sg, double t)
+         {
+             if (sg.T == 'L') return Pt(sg.P[0] + (sg.Q[0] - sg.P[0]) * t, sg.P[1] + (sg.Q[1] - sg.P[1]) * t);
+             double a0 = Math.Atan2(sg.P[1] - sg.C[1], sg.P[0] - sg.C[0]), a = a0 + (sg.Ccw ? 1 : -1) * sg.Sweep * t;
+             return Pt(sg.C[0] + sg.R * Math.Cos(a), sg.C[1] + sg.R * Math.Sin(a));
+         }
+ 
+         // Doc lai NC vua tao va doi chieu voi DXF: (1) moi doi tuong DXF phai co duong cat NC trung toa do (tru khe joint o cuoi duong cat);
+         // (2) moi duong cat NC phai nam tren doi tuong DXF (tru toi da 3 doan dan vao dau moi duong cat). Sai so 0.03 mm.
+         static void VerifyNc(Prims P, List<string> body, double gap)
+         {
+             const double tol = 0.03;
+             var dxf = new List<Seg>(); var dxfCirc = new List<Seg>();
+             foreach (var g in P.Segs) if ((g.T == 'L' ? Dist(g.P, g.Q) : g.R * g.Sweep) >= 0.02) dxf.Add(g);
+             foreach (var c in P.Circles) dxfCirc.Add(new Seg { T = 'A', C = Pt(c.Cx, c.Cy), R = c.R, P = Pt(c.Cx + c.R, c.Cy), Q = Pt(c.Cx + c.R, c.Cy), Sweep = TAU, Ccw = true, Col = c.Col });
+             var dxfAll = new List<Seg>(dxf); dxfAll.AddRange(dxfCirc);
+             // ---- doc NC ----
+             var blocks = new List<List<Seg>>(); var pierces = new List<KeyValuePair<int, double[]>>(); var ends = new List<double[]>();
+             double[] cur = Pt(0, 0); List<Seg> blk = null;
+             foreach (string line in body)
+             {
+                 if (line.StartsWith("M98P")) { pierces.Add(new KeyValuePair<int, double[]>(int.Parse(line.Substring(4), Inv), cur)); blk = new List<Seg>(); blocks.Add(blk); continue; }
+                 if (line == "M121") { if (blk != null) ends.Add(cur); blk = null; continue; }
+                 var tk = Regex.Matches(line, @"([A-Z])(-?\d+\.?\d*|-?\.\d+)").Cast<Match>().Select(m => new KeyValuePair<char, double>(m.Groups[1].Value[0], double.Parse(m.Groups[2].Value, Inv))).ToList();
+                 int mv = -1; double x = cur[0], y = cur[1], I = 0, J = 0;
+                 foreach (var t in tk)
+                 {
+                     if (t.Key == 'G' && t.Value <= 3 && mv < 0) mv = (int)t.Value;
+                     else if (t.Key == 'X') x = t.Value; else if (t.Key == 'Y') y = t.Value; else if (t.Key == 'I') I = t.Value; else if (t.Key == 'J') J = t.Value;
+                 }
+                 if (mv < 0) continue;
+                 double[] q = Pt(x, y);
+                 if (mv == 0) { cur = q; continue; }
+                 Seg sgm;
+                 if (mv == 1) sgm = new Seg { T = 'L', P = cur, Q = q };
+                 else
+                 {
+                     double[] c = Pt(cur[0] + I, cur[1] + J); double r = Math.Sqrt(I * I + J * J), a0 = Math.Atan2(cur[1] - c[1], cur[0] - c[0]), a1 = Math.Atan2(q[1] - c[1], q[0] - c[0]);
+                     bool ccw = mv == 3; double sw = ccw ? Mod(a1 - a0, TAU) : Mod(a0 - a1, TAU); if (sw < 1e-9) sw = TAU;
+                     sgm = new Seg { T = 'A', C = c, R = r, P = cur, Q = q, Sweep = sw, Ccw = ccw };
+                 }
+                 if (blk != null) blk.Add(sgm);
+                 cur = q;
+             }
+             var ncAll = blocks.SelectMany(b => b).ToList();
+             var errs = new List<string>();
+             Func<double[], string> at = q => "(" + Fmt(q[0]) + ", " + Fmt(q[1]) + ")";
+             Func<Seg, string> nm = g => (g.T == 'L' ? "LINE" : (g.Sweep >= TAU - 1e-6 ? "CIRCLE" : "ARC")) + " (" + ColVN(g.Col) + ") " + at(g.P) + (g.T == 'L' || g.Sweep < TAU - 1e-6 ? " → " + at(g.Q) : " R" + Fmt(g.R));
+             // ---- (1) DXF -> NC ----
+             var ncIdx = new GeoIndex(ncAll);
+             foreach (var g in dxfAll)
+             {
+                 double len = g.T == 'L' ? Dist(g.P, g.Q) : g.R * g.Sweep; int n = Math.Min(400, Math.Max(4, (int)Math.Ceiling(len / 2)));
+                 for (int i = 0; i <= n; i++)
+                 {
+                     double[] q = SegAt(g, (double)i / n);
+                     if (ncIdx.Near(q, tol)) continue;
+                     if (ends.Any(e => Dist(e, q) <= gap + tol)) continue;   // khe joint o cuoi duong cat
+                     errs.Add("đối tượng DXF " + nm(g) + " không có trong NC, thiếu gần " + at(q)); break;
+                 }
+             }
+             var mk = new List<double[]>(P.Js); mk.AddRange(P.Marks.Values);
+             foreach (var pnt in P.Points)
+             {
+                 var q = Pt(pnt.X, pnt.Y);
+                 if (mk.Any(m => Dist(m, q) < 1e-3) || (pnt.Col != "L" && pnt.Col != "green")) continue;
+                 int code = pnt.Col == "L" ? 9016 : 9010;
+                 if (!pierces.Any(pc => pc.Key == code && Dist(pc.Value, q) <= tol)) errs.Add("POINT (" + ColVN(pnt.Col) + ") tại " + at(q) + " không có điểm đục M98P" + code + " trong NC");
+             }
+             // ---- (2) NC -> DXF ----
+             var dxfIdx = new GeoIndex(dxfAll);
+             Func<Seg, bool> onDxf = m =>
+             {
+                 double len = m.T == 'L' ? Dist(m.P, m.Q) : m.R * m.Sweep; int n = Math.Min(200, Math.Max(4, (int)Math.Ceiling(len / 1.0)));
+                 for (int i = 0; i <= n; i++) if (!dxfIdx.Near(SegAt(m, (double)i / n), tol)) return false;
+                 return true;
+             };
+             foreach (var b in blocks)
+             {
+                 if (b.Count == 0) continue;
+                 int i0 = b.FindIndex(m => onDxf(m));
+                 if (i0 < 0 || i0 > 3) { errs.Add("đường cắt NC " + nm(b[Math.Max(0, Math.Min(i0 < 0 ? 0 : 3, b.Count - 1))]) + " không nằm trên đối tượng DXF nào"); continue; }
+                 for (int k = i0 + 1; k < b.Count; k++) if (!onDxf(b[k])) { errs.Add("đường cắt NC " + nm(b[k]) + " không nằm trên đối tượng DXF nào"); break; }
+             }
+             if (errs.Count > 0)
+                 throw new NCError("Tọa độ NC không khớp DXF (sai số 0.03 mm), " + errs.Count + " chỗ: " + string.Join("; ", errs.Take(5)) + (errs.Count > 5 ? "; ..." : "") + ". Không tạo NC.");
+         }
+ 
+             VerifyNc(P, body, Math.Max(jointOut, jointHole));   // doi chieu toa do NC voi DXF (muc 1.12)
```
