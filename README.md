# Social Network Data on Chinese Buddhism in the Ming and Qing: An Expanded Dataset Based on Qing Genealogies of the Vinaya Tradition
# 明清時期漢傳佛教的社會網絡：基於清代律宗燈譜的擴充資料

This repository provides social network data from Vinaya sources accompanying my paper:

`Lepneva, Mariia. "The Dynamics of Chinese Buddhism in the Ming and Qing: Social Network Analysis Based on a Combined Dataset." Journal of the European Association of Chinese Studies (forthcoming)`

The primary sources for this study are two underutilized eighteenth-century Vinaya genealogies: _Nanshan zongtong_ 南山宗統 (Genealogy of the Nanshan tradition, compiled 1743, edited 1790s) and _Lüzong dengpu_ 律宗燈譜 (Genealogy of the lamp of the Vinaya tradition, compiled 1765, edited 1790s; B no. 118, vol. 22). All individuals, including monastics and lay associates, from disciple lists and biographical texts have been integrated into the new dataset. Additional data was extracted from other sources, including biographies in two key monastery gazetteers: _Dinghushan Qingyunsi zhi_ 鼎湖山慶雲寺志 (Gazetteer of Qingyun Monastery on Mount Dinghu; ZFSH, part 1, vol. 47–48, no. g051), a major Vinaya centre in Guangdong, and _Jianlongsi zhilüe_ 建隆寺志畧 (Brief gazetteer of Jianlong Monastery; ZFC, vol. 54, no. y078), a Baohua sublineage monastery in Yangzhou. 

The dataset presented here combines the new Vinaya data with the Ming, Ming-Qing transition, and Qing data from the [“Historical Social Network of Chinese Buddhism” dataset](https://github.com/mbingenheimer/ChineseBuddhism_SNA) (ver. 2021-06).

When using the *gephi files, please first run the Filter-Attributes-Equal by dynastynum (value=1) to remove nodes that belong to other periods. (To build the dataset, I first extracted all nodes labeled as 明, 明-清, and 清 from the Nodes table of the "Historical Social Network of Chinese Buddhism" dataset, and appended my new nodes to the same Excel file. I created a variable, dynastynum, assigning a value of 1 to all nodes in my table. I then used the full Edges file from the "Historical Social Network of Chinese Buddhism" dataset and appended my new edges to it. When the graph is built in Gephi, it automatically reconstructs nodes that are not listed in the Nodes table but are required by the Edges table. To remove these redundant nodes from the visualization, I filtered them out by selecting dynastynum = 1.)

The repository includes Gephi files, image files, and Excel files.

This research was supported by the Research Foundation Flanders (FWO) within the framework of the postdoctoral project ‘Vinaya revival on Baohua mountain in Ming-Qing China’ (file
no. 1254524 N).

# Citation:
If you are using this dataset please cite:

`Lepneva, Mariia. "Social Network Data on Chinese Buddhism in the Ming and Qing: An Expanded Dataset Based on Qing Genealogies of the Vinaya Tradition." 2025. https://github.com/Mariia-Lepneva/Vinaya_monastics_in_Qing_genealogies`

# License:
This work is licensed under a [Creative Commons Attribution-ShareAlike 4.0 International License](http://creativecommons.org/licenses/by-sa/4.0/).

[Mariia Lepneva](https://research.flw.ugent.be/en/mariia.lepneva)
