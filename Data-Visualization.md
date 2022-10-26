* pal_discrete() & pal_continuous:  adapted from archR can use to overwrite default colors
```
DimPlot(seurat, group.by = "cell_type")+scale_color_manual(values = pal_discrete(set = "fallDay", values = levels(factor(seurat$cell_type))))
```
<p align="center"><img src="blob/fallDay_pal.png" alt="" width="500"></a></p>

* sfc() : returns beautiful rainbow colors that can be scrambled
```
DimPlot(seurat, group.by = "cell_type")+scale_color_manual(values = sfc(n=9, scramble = F))
```

<p align="center"><img src="blob/sfc_pal.png" alt="" width="500"></a></p>

* viewmastr_theme() : makes the background transparent 
```
DimPlot(seurat, group.by = "cell_type")+scale_color_manual(values = sfc(n=9, scramble = F))+viewmastr_theme()
```

<p align="center"><img src="blob/viewmastr_theme.png" alt="" width="500"></a></p>