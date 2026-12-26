# Nhat ky thay doi ma nguon ngay 26-12-2026

## 05:20 - bien dich thanh cong (mcs/mono; NC_Tool.exe chua build lai)
```diff
--- Core.cs
+         public const double MaxThick = 25;   // do day toi da cho phep (muc 2.3)
+             if (t > MaxThick + 1e-9) throw new NCError("Độ dày " + t.ToString("0.##", Inv) + " mm lớn hơn giới hạn " + MaxThick.ToString("0.##", Inv) + " mm, chưa có quy tắc");   // ap cho moi nguon: Excel, nhap tay, dong lenh
--- Excel.cs
+                 if (t > Core.MaxThick + 1e-9)
+                 {
+                     string m2 = "Dòng " + (r + 1) + " (" + code + "): độ dày " + t.ToString("0.##", CultureInfo.InvariantCulture) + " mm lớn hơn giới hạn " + Core.MaxThick.ToString("0.##", CultureInfo.InvariantCulture) + " mm";
+                     T.Warnings.Add(m2 + ", mã này không chuyển đổi được"); if (code != "") T.Bad[Norm(code)] = "Excel " + m2;
+                     continue;
+                 }
```
