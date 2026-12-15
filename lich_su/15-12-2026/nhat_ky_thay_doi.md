# Nhat ky thay doi ma nguon ngay 15-12-2026


## 19:32 - bien dich thanh cong
```diff
--- Core.cs
+         static List<Pick> EntryCandidates(List<Seg> loop, bool vertTop, double minEdge)
+                 var lsT = loop.Where(x => x.T == 'L').ToList(); if (lsT.Any(x => Dist(x.P, x.Q) >= minEdge - 1e-6)) lsT = lsT.Where(x => Dist(x.P, x.Q) >= minEdge - 1e-6).ToList();   // canh qua ngan (< piercing lo) khong dung de vao (ca 26-076799)
+                         if (!ccw.Any(x => x.T == 'L'))
+                             // lo chi gom cung (vd lo o khoa) xu ly nhu lo dai: khoang cach tam-tam xa nhat giua cac cung >= 10 moi co joint (ca 26-076146)
+                             var cens = new List<double[]>();
+                             foreach (var x in ccw) if (!cens.Any(q => Dist(q, x.C) < 1e-3)) cens.Add(x.C);
+                             double cc2 = 0; for (int i1 = 0; i1 < cens.Count; i1++) for (int i2 = i1 + 1; i2 < cens.Count; i2++) cc2 = Math.Max(cc2, Dist(cens[i1], cens[i2]));
+                             hasJ = cc2 >= 10 - 1e-9;
+                         else hasJ = sz >= 15 - 1e-9;
+                 var cands = EntryCandidates(ccw, !hasJ, pierceHole);
+                 double effHalf = perp / 2;
+                 if (!sel.R.HasValue) for (int ix = 0; ix < ccw.Count; ix++) if (ccw[ix].T == 'L' && OnSeg(ccw[ix], sel.Pt, 1e-4))
+                     // chieu dai canh vao, cong them doan tiep tuyen cua cung bo goc R <= 5 hai dau
+                     double el = Dist(ccw[ix].P, ccw[ix].Q);
+                     foreach (int nb in new[] { (ix + ccw.Count - 1) % ccw.Count, (ix + 1) % ccw.Count })
+                         if (ccw[nb].T == 'A' && ccw[nb].R <= 5 + 1e-9 && ccw[nb].Ccw) el += ccw[nb].R * Math.Tan(ccw[nb].Sweep / 2);
+                     effHalf = el / 2; break;
+                 }   // vao canh thang: nua chieu dai canh vao (ca 26-074987, 26-076739)
+                 double dpi = (sel.R.HasValue && sel.R.Value < pierceHole) ? sel.R.Value : Math.Min(pierceHole, effHalf);
+                 var outs = ends.Where(e => !Inside(e, sg) || A.Holes.Any(hl => Inside(e, Chain(hl)))).ToList();   // dau khong nam trong vat lieu: ngoai phoi hoac trong lo (ca 26-074752)
+                 var sseq = ChainOpenFrom(L, st); double[] spp = st;
+                 if (ExtendOut(st, sg, 3) != null) { var stg = TanAt(sseq[0], false); spp = Pt(st[0] - 3 * stg[0], st[1] - 3 * stg[1]); sseq.Insert(0, new Seg { T = 'L', P = spp, Q = st }); }   // dau cham bien ngoai: duc keo dai 3 mm nhu kegaki (ca 26-075801)
+                 slits.Add(new Op { Pp = spp, Segs = sseq, Code = 9010, G41 = true });
+                 var grp = remH.Where(h => Math.Abs(h.Area - remH[0].Area) < Math.Min(5.0, Math.Max(1e-3, 0.06 * remH[0].Area))).ToList();
+                         {
+                         }
+                 {
-         static List<Pick> EntryCandidates(List<Seg> loop, bool vertTop)
-                 var lsT = loop.Where(x => x.T == 'L').ToList();
-                         hasJ = sz >= 15 - 1e-9;
-                 var cands = EntryCandidates(ccw, !hasJ);
-                 double dpi = (sel.R.HasValue && sel.R.Value < pierceHole) ? sel.R.Value : Math.Min(pierceHole, perp / 2);
-                 var outs = ends.Where(e => !Inside(e, sg)).ToList();
-                 slits.Add(new Op { Pp = st, Segs = ChainOpenFrom(L, st), Code = 9010, G41 = true });
-                 var grp = remH.Where(h => Math.Abs(h.Area - remH[0].Area) < Math.Max(1e-3, 0.06 * remH[0].Area)).ToList();
```
