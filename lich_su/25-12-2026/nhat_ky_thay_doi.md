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
