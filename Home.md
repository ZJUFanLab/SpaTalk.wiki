## SpaTalk functions
SpaTalk package consists of five types of functions, namely the <a href="#Datasets">`Datasets`</a>, <a href="#Preprocessing">`Preprocessing`</a>, <a href="#Main">`Main`</a>, <a href="#Visulization">`Visulization`</a>, <a href="#Demo">`Demo data`</a>.

__Please refer to the [tutorial vignette](https://raw.githack.com/ZJUFanLab/SpaTalk/main/vignettes/tutorial.html) with demo data processing steps. Detailed functions see the [document](https://raw.githack.com/ZJUFanLab/SpaTalk/main/vignettes/SpaTalk.pdf)__

### [Datasets](#Datasets)
- __`geneinfo`__ Gene symbols of Human and Mouse updated on June 30, 2021 for revising count matrix

  - __[Use customed geneinfo]()__

- __`lrpairs`__ Ligand-receptor pairs of Humanand Mouse containing 3398 human and 2033 mouse pairs

  - __[Use customed lrpairs]()__

- __`pathways`__ KEGG pathways and Reactomes of Human and Mouse for intra-cellular genes and transcription factors

  - __[Use customed pathways]()__

### [Preprocessing](#Preprocessing)
- __`rev_gene()`__ Revise gene symbols

- __`generate_spot()`__ Generate pseudo spot st_data with single-cell st_data

- __`createSpaTalk()`__ Create SpaTalk object using spatial transcriptomics data

### [Main](#Main)
- __`dec_celltype()`__ Identify the cellular composition with [non-negative regression]()

- __`find_lr_path()`__ Find downstream targets and transcriptional factors for receptors

- __`dec_cci()`__ Identify the cell-cell communications

- __`dec_cci_all()`__ Identify the all cell-cell communications

- __`get_lr_path()`__ Get LR and downstream pathways

- __`set_expected_cell()`__ Set the expected cell for each spot.

### [Visulization](#Visulization) (cell types)
- __`plot_st_pie_generate()`__ Plot scatterpie for data generated from `generate_spot()`

- __`plot_st_pie()`__ Plot scatterpie for spot-based ST data `SpaTalk` object

<div align=center>
<img src='https://github.com/ZJUFanLab/SpaTalk/blob/main/img/st_pie.png' width="60%" height="60%" align=center>
</div>

- __`plot_st_gene()`__ Point plot with spatial distribution of a gene

<div align=center>
<img src='https://github.com/ZJUFanLab/SpaTalk/blob/main/img/st_gene_spot.png' width="60%" height="60%" align=center>
</div>

- __`plot_st_gene()`__ Point plot with spatial distribution of a gene

<div align=center>
<img src='https://github.com/ZJUFanLab/SpaTalk/blob/main/img/st_gene_cell.png' width="60%" height="60%" align=center>
</div>

- __`plot_st_celltype()`__ Ponit plot with spatial distribution of a single predicted cell type

<div align=center>
<img src='https://github.com/ZJUFanLab/SpaTalk/blob/main/img/st_celltype.png' width="60%" height="60%" align=center>
</div>

- __`plot_st_celltype_density()`__ Plot spatial density of a single predicted cell type

<div align=center>
<img src='https://github.com/ZJUFanLab/SpaTalk/blob/main/img/st_celltype_density.png' width="60%" height="60%" align=center>
</div>

- __`plot_st_celltype_density()`__ Plot spatial density of a single predicted cell type

<div align=center>
<img src='https://github.com/ZJUFanLab/SpaTalk/blob/main/img/st_celltype_raster.png' width="60%" height="60%" align=center>
</div>

- __`plot_st_celltype_percent()`__ Ponit plot with spatial distribution of a single predicted cell type percent

<div align=center>
<img src='https://github.com/ZJUFanLab/SpaTalk/blob/main/img/st_celltype_percent.png' width="60%" height="60%" align=center>
</div>

- __`plot_st_celltype_all()`__ Ponit plot with spatial distribution of all predicted cell types

<div align=center>
<img src='https://github.com/ZJUFanLab/SpaTalk/blob/main/img/st_celltype_all.png' width="60%" height="60%" align=center>
</div>

- __`plot_st_cor_heatmap()`__ Heatpmap of correlation between marker gene expression and cell type percent

<div align=center>
<img src='https://github.com/ZJUFanLab/SpaTalk/blob/main/img/cor_heatmap.png' width="40%" height="40%" align=center>
</div>

### Visulization (cell-cell communications)
- __`plot_ccdist()`__ Point plot with spatial distribution of celltype_sender and celltype_receiver

- __`plot_cci_lrpairs(type = "sig")`__ Heatmap with LR pairs of celltype_sender and celltype_receiver

<div align=center>
<img src='https://github.com/ZJUFanLab/SpaTalk/blob/main/img/plot_cci_lrpairs.png' width="60%" height="60%" align=center>
</div>

- __`plot_cci_lrpairs(type = "number")`__ Heatmap with the number of spatial LRI pairs of celltype_sender and celltype_receiver

<div align=center>
<img src='https://github.com/ZJUFanLab/SpaTalk/blob/main/img/plot_cci_lrpairs_num.png' width="60%" height="60%" align=center>
</div>

- __`plot_lrpair()`__ Point plot with LR pair from celltype_sender to celltype_receiver

<div align=center>
<img src='https://github.com/ZJUFanLab/SpaTalk/blob/main/img/plot_lrpair.png' width="60%" height="60%" align=center>
</div>

- __`plot_lrpair_vln()`__ Violin plot spatial distance of LR pair between senders and receivers and between all cell-cell pairs

<div align=center>
<img src='https://github.com/ZJUFanLab/SpaTalk/blob/main/img/plot_lrpair_vln.png' width="50%" height="50%" align=center>
</div>

- __`plot_lr_path()`__ Plot network with LR and downstream pathways

<div align=center>
<img src='https://github.com/ZJUFanLab/SpaTalk/blob/main/img/plot_lr_path.png' width="60%" height="60%" align=center>
</div>

- __`plot_path2gene()`__ River plot of significantly activated pathways and related downstream genes of receptors

<div align=center>
<img src='https://github.com/ZJUFanLab/SpaTalk/blob/main/img/plot_path2gene.png' width="60%" height="60%" align=center>
</div>

### [Demo data](#Demo)
- __`demo_st_data()`__ demo spot-based ST data

- __`demo_st_meta()`__ demo spot-based ST meta

- __`demo_st_sc_data()`__ demo single-cell ST data

- __`demo_st_sc_meta()`__ demo single-cell ST meta

- __`demo_sc_data()`__ demo scRNA-seq data

- __`demo_geneinfo()`__ demo geneinfo

- __`demo_lrpairs()`__ demo lrpairs

- __`demo_pathways()`__ demo pathways

- __`demo_dec_result()`__ demo dec_result
