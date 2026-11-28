# Nhat ky thay doi ma nguon ngay 28-11-2026


## 08:53 - bien dich thanh cong
```diff
--- Core.cs
+             var caps = groups.Where(gr => gr[0].T == 'A' && gr[0].Ccw && gr.Sum(x => x.Sweep) >= 170 * Math.PI / 180 - 1e-6 && gr.Sum(x => x.Sweep) < TAU - 1e-6)   // phan nho = nua tron (>= 170 do); bo goc dinh nhon 150-170 do khong tinh (ca 26-069742)
+                         // tam giac theo truc (ca 26-069742): lo dung (cao > rong) vao canh quay xuong duoi nhat, lo ngang/vuong vao canh quay sang trai nhat
+                         // phap tuyen ngoai cua canh P->Q tren vong nguoc chieu kim dong ho la (dy, -dx)/len
+                         double tx = horiz ? -1 : 0, ty = horiz ? 0 : -1;
+                         Seg g = longs.OrderByDescending(x => { double l = Dist(x.P, x.Q); return Math.Round(((x.Q[1] - x.P[1]) * tx - (x.Q[0] - x.P[0]) * ty) / l, 6); })
+                                      .ThenByDescending(x => Dist(x.P, x.Q)).First();
+                         double len = Dist(g.P, g.Q);
+                     if (touching.Count == 2)   // ca hai dau cham bien: uu tien dau nam tren canh bao ngoai cung cua phoi (ca 26-069514)
+                         var ob = LoopBBox(sg);
+                         Func<double[], bool> onBox = p => Math.Abs(p[0] - ob.X0) < 1e-3 || Math.Abs(p[0] - ob.X1) < 1e-3 || Math.Abs(p[1] - ob.Y0) < 1e-3 || Math.Abs(p[1] - ob.Y1) < 1e-3;
+                         var onB = touching.Where(c => onBox(c.e)).ToList();
+                         if (onB.Count == 1) pool = onB;
+                     {
+                     }
-             var caps = groups.Where(gr => gr[0].T == 'A' && gr[0].Ccw && gr.Sum(x => x.Sweep) >= 150 * Math.PI / 180 - 1e-6 && gr.Sum(x => x.Sweep) < TAU - 1e-6)
-                         Seg g = longs.OrderByDescending(x => Dist(x.P, x.Q)).First(); double len = Dist(g.P, g.Q);
```
