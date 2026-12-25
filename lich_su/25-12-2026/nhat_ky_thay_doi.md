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
