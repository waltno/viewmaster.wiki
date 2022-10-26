* pal_discrete() & pal_continuous:  adapted from archR can use to overwrite default colors
```
DimPlot(seurat, group.by = "cell_type")+scale_color_manual(values = pal_discrete(set = "fallDay", values = levels(factor(seurat$cell_type))))
```
![](https://github.com/waltno/viewmaster/blob/main/blob/fallDay_pal.png)
* sfc() : returns beautiful rainbow colors that can be scrambled
```
DimPlot(seurat, group.by = "cell_type")+scale_color_manual(values = sfc(n=9, scramble = F))
```
![](https://github.com/waltno/viewmaster/blob/main/blob/sfc_pal.png)
* viewmastr_theme() : makes the background transparent 
```
DimPlot(seurat, group.by = "cell_type")+scale_color_manual(values = sfc(n=9, scramble = F))+viewmastr_theme()
```
![](https://github.com/waltno/viewmaster/blob/main/blob/viewmastr_theme.png)