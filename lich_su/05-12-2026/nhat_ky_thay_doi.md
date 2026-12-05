# Nhat ky thay doi ma nguon ngay 05-12-2026


## 07:48 - bien dich thanh cong
```diff
--- Core.cs
+         static string ColorName(Ent e)
+             int n = 256; string c = Get(e, "62"); if (c != null) int.TryParse(c, NumberStyles.Integer, Inv, out n);
+             string nm = n == 1 ? "đỏ" : n == 2 ? "vàng" : n == 3 ? "xanh lá" : n == 4 ? "xanh lơ" : n == 5 ? "xanh dương" : n == 6 ? "tím" : n == 8 || n == 9 ? "xám" : "";
+             return "màu " + n + (nm != "" ? " (" + nm + ")" : "");
+             // Doi tuong la (mau khac by layer/xanh/do, loai doi tuong khong co quy tac): bao loi thay vi bo qua (tu 05-12-2026, ca 26-074047)
+             var strange = new List<string>();
+             Action<Ent, Mat, string> odd = (en, m, what) =>
+                 string at = "";
+                 double x, y;
+                 if (double.TryParse(Get(en, "10") ?? "", NumberStyles.Float, Inv, out x) && double.TryParse(Get(en, "20") ?? "", NumberStyles.Float, Inv, out y))
+                 { var w = m.Ap(x, y); at = " tại (" + Fmt(w[0]) + ", " + Fmt(w[1]) + ")"; }
+                 strange.Add(en.Type + " " + what + at);
+                         if (col == "other") { odd(en, m, ColorName(en)); break; }
+                         if (col == "other" || col == "red") { odd(en, m, ColorName(en)); break; }   // POINT chi co quy tac cho by layer (9016) va xanh
+                             if (!blocks.TryGetValue(bn, out kids)) { odd(en, m, "thiếu định nghĩa khối \"" + bn + "\""); break; }
+                             if (col == "other") { odd(en, m, ColorName(en)); break; }
+                     default:
+                         if ((Get(en, "67") ?? "0").Trim() == "1") break;   // doi tuong trong paper space (khung ban ve) khong tinh
+                         if (dashed) { ign("đường nét đứt (đường uốn)"); break; }
+                         odd(en, m, "(loại đối tượng chưa có quy tắc)");
+                         break;
+             if (strange.Count > 0)
+                 throw new NCError("DXF có " + strange.Count + " đối tượng lạ (không thuộc quy tắc: chỉ nhận by layer, xanh lá, đỏ; POINT by layer hoặc xanh lá):\n- "
+                     + string.Join("\n- ", strange.Take(10)) + (strange.Count > 10 ? "\n- ... và " + (strange.Count - 10) + " đối tượng khác" : "")
+                     + "\nHãy xóa hoặc đổi màu các đối tượng này rồi chuyển lại.");
+         {
+ 
+             {
+             };
+         }
-                         if (col == "other") { ign("đối tượng màu khác (không phải by layer/xanh/đỏ)"); break; }
-                         if (col == "other") { ign("POINT màu khác"); break; }
-                             if (!blocks.TryGetValue(bn, out kids)) { ign("INSERT thiếu định nghĩa khối \"" + bn + "\""); break; }
-                             if (col == "other") { ign("đối tượng màu khác (không phải by layer/xanh/đỏ)"); break; }
-             if (P.Points.Any(p => p.Col == "red")) warnings.Add("POINT màu đỏ: không có quy tắc, đã bỏ qua");
```

## 07:49 - bien dich thanh cong
```diff
--- Program.cs
+                 else foreach (var line in (f.Error ?? "Lỗi").Split('\n')) if (line.Trim() != "") warn.Items.Add(new Msg { Kind = 2, Text = line.TrimEnd('\r') });   // loi nhieu dong: moi dong mot muc
-                 else warn.Items.Add(new Msg { Kind = 2, Text = f.Error });
--- Ui.cs
+             string sub = err ? (f.Row == null && f.Prims != null ? "Mã không có trong Excel" : (f.Error ?? "Lỗi").Split('\n')[0]) : f.Row.Group + " · " + f.Row.MaterialText + " · t" + f.Row.Thick.ToString("0.##", CultureInfo.InvariantCulture);
-             string sub = err ? (f.Row == null && f.Prims != null ? "Mã không có trong Excel" : (f.Error ?? "Lỗi")) : f.Row.Group + " · " + f.Row.MaterialText + " · t" + f.Row.Thick.ToString("0.##", CultureInfo.InvariantCulture);
```

## 08:01 - bien dich thanh cong
```diff
--- Core.cs
+             bool tilt = !tri && caps.Count == 0 && loop.Count(g => g.T == 'L') >= 3
+                 && loop.All(g => g.T == 'L' ? (Math.Abs(g.P[0] - g.Q[0]) > 1e-3 && Math.Abs(g.P[1] - g.Q[1]) > 1e-3) : g.R <= 5 + 1e-9);   // cho phep bo goc R <= 5 (ca 26-074232)
+             if (tilt)
+                 // canh ngan nhat (sai so 0.01), bang nhau thi canh thap nhat (trung diem Y nho nhat, sai so 0.01), van bang thi trai nhat - ca 26-062754, 26-065394, 26-074232
+                 var lsT = loop.Where(x => x.T == 'L').ToList();
+                 double minL = lsT.Min(x => Dist(x.P, x.Q));
+                 var shortT = lsT.Where(x => Dist(x.P, x.Q) <= minL + 0.01).ToList();
+                 double minMy = shortT.Min(x => (x.P[1] + x.Q[1]) / 2);
+                 Seg g = shortT.Where(x => (x.P[1] + x.Q[1]) / 2 <= minMy + 0.01).OrderBy(x => (x.P[0] + x.Q[0]) / 2).First(); double len = Dist(g.P, g.Q);
+             if (!tri && !tilt && caps.Count == 0 && loop.Any(x => x.T == 'A' && !x.Ccw && x.R > 5 + 1e-9) && loop.Any(x => x.T == 'L'))
+                 double rCon = loop.Where(x => x.T == 'A' && !x.Ccw && x.R > 5 + 1e-9).Max(x => x.R);
+                 var lsC = loop.Select((x, i) => new { x, i }).Where(o => o.x.T == 'L').ToList();
+                 double maxLc = lsC.Max(o => Dist(o.x.P, o.x.Q));
+                 var topC = lsC.Where(o => Dist(o.x.P, o.x.Q) >= maxLc - 0.01).ToList();
+                 Func<int, bool> beforeConcave = i =>
+                     int k = (i + 1) % n;
+                     for (int gd = 0; gd < n && loop[k].T == 'A' && loop[k].Ccw && loop[k].R < rCon - 1e-6; gd++) k = (k + 1) % n;   // bo qua cung bo goc loi nho hon cung lom
+                     return loop[k].T == 'A' && !loop[k].Ccw && loop[k].R > 5 + 1e-9;
+                 var pk = topC.FirstOrDefault(o => beforeConcave(o.i)) ?? topC[0];
+                 Seg g = pk.x; double len = Dist(g.P, g.Q);
+                 add(new Pick { Pt = Pt((g.P[0] + g.Q[0]) / 2, (g.P[1] + g.Q[1]) / 2), Dir = Pt(-(g.Q[1] - g.P[1]) / len, (g.Q[0] - g.P[0]) / len), R = null, Tier = 10 });
+                 };
+                         var bq = LoopBBox(ccw); double sz = Math.Max(bq.X1 - bq.X0, bq.Y1 - bq.Y0);
+                         // lo nghieng (moi canh thang deu xien, chi co bo goc R <= 5): do kich thuoc theo huong canh dai nhat cua lo, khong theo Ox/Oy
+                         if (ccw.Count(x => x.T == 'L') >= 3 && ccw.All(x => x.T == 'L' ? (Math.Abs(x.P[0] - x.Q[0]) > 1e-3 && Math.Abs(x.P[1] - x.Q[1]) > 1e-3) : x.R <= 5 + 1e-9))
+                         {
+                             Seg lg = ccw.Where(x => x.T == 'L').OrderByDescending(x => Dist(x.P, x.Q)).First(); double ll = Dist(lg.P, lg.Q);
+                             double ux = (lg.Q[0] - lg.P[0]) / ll, uy = (lg.Q[1] - lg.P[1]) / ll;
+                             var pts = new List<double[]>();
+                             foreach (var x in ccw)
+                             {
+                                 pts.Add(x.P);
+                                 if (x.T == 'A') { double a0 = Math.Atan2(x.P[1] - x.C[1], x.P[0] - x.C[0]); for (int k = 1; k <= 32; k++) { double a = a0 + (x.Ccw ? 1 : -1) * x.Sweep * k / 32; pts.Add(Pt(x.C[0] + x.R * Math.Cos(a), x.C[1] + x.R * Math.Sin(a))); } }
+                             }
+                             double su = pts.Max(p => p[0] * ux + p[1] * uy) - pts.Min(p => p[0] * ux + p[1] * uy), sv = pts.Max(p => -p[0] * uy + p[1] * ux) - pts.Min(p => -p[0] * uy + p[1] * ux);
+                             sz = Math.Max(su, sv);
+                         }
+                         hasJ = sz >= 15 - 1e-9;
+                     else
+                 Op hh = grp.OrderBy(x => Math.Round(Dist(pos, x.Pp), 3)).ThenBy(x => Math.Round(x.Pp[1], 3)).ThenBy(x => x.Pp[0]).First();
+                 if (Ee == null)
+                     double bcx = (bb.X0 + bb.X1) / 2, bcy = (bb.Y0 + bb.Y1) / 2, bw0 = bb.X1 - bb.X0, bh0 = bb.Y1 - bb.Y0, half = Math.Max(bw0, bh0) / 2;
+                     if (Math.Abs(bw0 - bh0) <= 0.05 * half)
+                         foreach (var la in sg.Where(q => q.T == 'A' && q.R > 5 + 1e-9 && Dist(q.C, Pt(bcx, bcy)) < 0.5 && Math.Abs(q.R - half) <= 0.05 * half))
+                         {
+                             double a225 = 1.25 * Math.PI, ap = Math.Atan2(la.P[1] - la.C[1], la.P[0] - la.C[0]);
+                             double ang = la.Ccw ? Mod(a225 - ap, TAU) : Mod(ap - a225, TAU);
+                             if (ang <= la.Sweep + 1e-9)
+                             {
+                                 Ee = Pt(la.C[0] + la.R * Math.Cos(a225), la.C[1] + la.R * Math.Sin(a225)); nrm = Pt(Math.Cos(a225), Math.Sin(a225));
+                                 warnings.Add("Phﾃｴi g蘯ｧn trﾃｲn (cﾃ｡c cung R" + Fmt(la.R) + " cﾃｹng tﾃ｢m khung bao): ﾄ黛ｻ･c t蘯｡i gﾃｳc 225ﾂｰ c盻ｧa cung, hﾆｰ盻嬾g ra ngoﾃi");
+                                 break;
+                             }
+                         }
+                     {
+                     }
+                 {
+             }
+             {
-             if (!tri && caps.Count == 0 && loop.All(g => g.T == 'L' && Math.Abs(g.P[0] - g.Q[0]) > 1e-3 && Math.Abs(g.P[1] - g.Q[1]) > 1e-3))
-                 // canh ngan nhat (sai so 0.01), bang nhau thi canh thap nhat (trung diem Y nho nhat) - ca 26-062754 va 26-065394
-                 int lo = 0; double bestLen = double.MaxValue, bestMidY = double.MaxValue;
-                 for (int i = 0; i < n; i++)
-                     double li = Dist(loop[i].P, loop[i].Q), my = (loop[i].P[1] + loop[i].Q[1]) / 2;
-                     if (li < bestLen - 0.01 || (Math.Abs(li - bestLen) <= 0.01 && my < bestMidY)) { lo = i; bestLen = li; bestMidY = my; }
-                 Seg g = loop[lo]; double len = Dist(g.P, g.Q);
-                     else { var bq = LoopBBox(ccw); hasJ = Math.Max(bq.X1 - bq.X0, bq.Y1 - bq.Y0) >= 15 - 1e-9; }
-                 Op hh = grp.OrderBy(x => Dist(pos, x.Pp)).First();
```
