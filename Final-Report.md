# Welcome to the NGS_transcriptomics Final Assignement report!
### The code used to get this results is available in the code_run section of this repository
### 1. Perform differential expression analysis between brain and liver using the EdgeR. Present results using a heatmap with hierarchical clustering in rows and columns and colored classification of differentially expressed genes (DEGs), i.e. overexpressed in brain versus liver and the other way around:

The first step of this analysis was performing a differential gene expression comparison between brain and liver using the package EdgeR. From this we obtained a list of the genes overexpressed in brain versus liver and overexpressed in liver versus brain. We have found 118 genes overexpressed in the first list and 107 genes in the second one. This data we represented it in a heatmap. In it we can easily spot how thw genes overexpressed in liver are almost the same underexpressed in brain and viceversa. In top we can see the clustering by tissue type and in the rigth side we have the EdgeR clustering. Another thing we can observe is that in the genes overexpressed in liver we have a higher proportioin of the same type of gene, processed gene, than in any of the other two tissues having a more heterogeneus distribution of gene types.

![heatmap-copy](https://user-images.githubusercontent.com/58266977/82362068-0e64e600-9a0c-11ea-9e31-613ed915e12f.png)

### 2. Perform gene ontology enrichment analysis of the two sets of DEGs using the command line wrapper of GOstats R package for biological processes. Plot results using any graphical representation and discuss results:

The second task we did was a gene ontology enrichment regarding the biological process, and we used REVIGO to graphycally represent the data we got at the end. We had obtained 131 enriched pathways in brain, and here they are organized by the biological process in which they are associated to:

![revigobrain](https://user-images.githubusercontent.com/58266977/82483569-decfdf80-9ad8-11ea-87ed-3661ac4039e7.png)

In this REVIGO representation we can observe many biological processes, and those being aggrupated in bigger clusters, depending on color. In green we have the majority of enriched pathways, related to the developement of the head and all the tissues we have in there as the retinas, the neurons or the central nervous system more in general. Regarding the violet cluster, we can see its majority corresponds to the regulation of transcription DNA template biological process, and it has similar processes aggrupated in this color, all related to the regulation and metabolism of nucleic acids. Other smaller but enriched biological processes include behavior, developemental processes and heterocycle metabolism. In conlusion, the enriched genes in brain have diverse functions, mainly related with the developement of the head and its tissues.

Now the REVIGO representation of the 119 enriched pathways of genes overexpressed in liver:

![revigoliver](https://user-images.githubusercontent.com/58266977/82552336-2cdcf580-9b62-11ea-957f-67f5adb8e388.png)

In this graph we can see in green the biggest aggrupation of pathways, with the three biggest being the negative regulation of hemostasis, negative regulation of coagulation and negative regulation of wound healing. All the green biological processes are related in some way to the regulation of the metabolism, with one being the lipid homeostasis, or the regulation of body fluid levels. All these processes are expected, given the role of the liver in the homesostasis processes that ocurr there to mantain all the levels of molecules constant in our body not depending on the caloric momentaneous intake. We see also other clusters related to acylglicerol catabolism and sterol transport, also biological processes done by the liver and critical to the well working of our bodies. One surprise cluster is the acute-phase one, but lately the liver has been revealed as a key actor in the immunological response to harmful external molecules.

### 3.Analyze differential splicing using SUPPA between brain and liver for skipping exon, intron retention, mutually exclusive exon and alternative first exon. Plot top results using heatmaps. Different thresholds may be chosen for each event type:

In this step we had to analyze differential splicing events using SUPPA between brain and liver. These events are skipping exon (SE), intron retention (RI), mutually exclusive exon (MX) and alternative first exon (AF). Once we have this SUPPA results, we plotted them in a heatmap for every event, maybe changing the PSI and p-values if needed. The PSI is the percent-spliced-in, and gives a value between 0 to 1 depending on the percentage we find the described splicing event, so higher value we find more the spliced event thatn the normal splicing. In the SE and AF event we used PSI of 0.5 and a p-value of 0.05, obtaining 11 and 16 splicing events respectively.

![seheatmap](https://user-images.githubusercontent.com/58266977/82559405-dbd3fe00-9b6f-11ea-9b36-4987784f8736.png)
SE heatmap

![afheatmap](https://user-images.githubusercontent.com/58266977/82559407-dd052b00-9b6f-11ea-9d5b-021703fe95c4.png)
AF heatmap

In the case of the splicing events MX and RI, we had to use a PSI of 0.3 because with a PSI of 0.5 we didn’t obtain any splicing event. The p-value was the same at 0.05, and we obtained 5 and 7 splicing events respectively.

![mxheatmap](https://user-images.githubusercontent.com/58266977/82559894-ae3b8480-9b70-11ea-9068-47c41b7fa819.png)
MX heatmap 

![riheatmap](https://user-images.githubusercontent.com/58266977/82559896-aed41b00-9b70-11ea-9c50-0eff12311ab3.png)
RI heatmap

In the SE and AF heatmaps we can observe a great differenciation between the PSI of those events between brain and liver, whereas this difference is much more small in MX and RI heatmaps, adding to that the modified PSI threshold to build those two letter heatmaps. In general much more different genes go through a SE or AF splicing event in brain that in liver, and this difference is reduced in the case of MX and RI splicing.

### 4.Find H3K4me3 peaks shared by brain and liver and the ones exclusively found in each tissue using the narrow peaks found in /tutorial/results using bedtools intersect. Show results using a bar plot colored by the color code used during the hands-on. Palette is availables at /tutorial/palettes/palTissue.txt. Any color may be chosen for shared peaks:

Now we will represent graphically all the H3K4me3 peaks, in three bars, one for the brain-specific, another for the liver-specific and another for the shared peaks. We will also represent the total number of peaks we detected. The number were 7114 peaks only in liver, 4813 only in brain and 19357 shared, making a total of 31284 H3K4me3 peaks detected.

![peaks](https://user-images.githubusercontent.com/58266977/82570337-bc45d100-9b81-11ea-9368-fd112420c869.png)

We have more peaks in liver, this indicating that the liver has more H3K4me3 signal than the brain. The vast majority of peaks are shared between the two tissues, though.

### 5.Create a BED file of 200bp up/downstream TSS of genes and overlap DEGs (step 1) with the 3 sets of H3K4me3 peaks classified in the previous step (4). Show three examples in the UCSC genome browser, including RNA-seq, ChIP-seq and ATAC-seq tracks. Ideally, one example of each peak set (i.e. shared peak, peak exclusively called in brain and peak exclusively called in liver). Discuss the integration of the three datasets in the TSS of the selected cases:

To do this step we will use the BED file of 200bp up/downstream TSS of genes created from the code of the Hands On. Then, we used the DEGs of brain vs liver to look in the coordinates of said TSS coresponding to these overexpressed genes. Then with the H3K4me3 peaks generated before and using the command bedtools intersect we will compare TSS overexpressed in brain with H3K4me3 peaks of brain, TSS overexpressed in liver and H3K4me3 peaks of liver and both TSS (liver and brain) with H3K4me3 common peaks, totally we will obtain four files. Finally we will use the UCSC to visualize the RNA-seq, ChIP-seq and ATAC-seq tracks on a shared peak, another only in brain and only in liver. 

Overexpressed in liver with specific H3K4me3 in that tissue: Sex hormone-binding globulin (SHBG)

![liverspecific](https://user-images.githubusercontent.com/58266977/82587360-506f6280-9b99-11ea-929a-b6a30b81be81.png)

In this gene we can see that in the RNAseq track is only present in the case of liver while in the brain is totally absent. In the track of ChiP-seq we see that there are tracks in both tissues, this is due to the fact that H3K4me3 is present in both tissues. However, in ATAC-seq track both tissues have presence but we can notice that is more constant in liver.

Overexpressed in brain with specific H3K4me3 in that tissue: G protein-gated K+ channel subunit 3 (GIRK3)

![brainespecific](https://user-images.githubusercontent.com/58266977/82587818-236f7f80-9b9a-11ea-8cdd-9e887b8304ef.png)

In this gene we only find the RNAseq track in brain, as expected. The ATACseq has a peak in both tissues, and the CHIPseq peak is stronger in the brain than in liver, as we expected. 

Overexpressed gene in liver, but with common peaks in both tissues: Carboxypeptidase N catalytic chain (CPN1)

![bothpeaks](https://user-images.githubusercontent.com/58266977/82590265-b4942580-9b9d-11ea-9866-75a64f620c46.png)

The RNAseq track is only in liver, as expected. The CHIPseq peak has more or less the same intensity in both tissues, given that the peaks should be common, and in the ATACseq track there are near the same peaks but with a small increase in liver. This could be caused by the gene overexpression in this tissue.


### 6.Show two examples of alternative first exons in the UCSC genome browser, including RNA-seq, ChIP-seq and ATAC-seq tracks. Discuss the integration of the three datasets in the TSS of the selected cases: 

The event known as alternative splicing (AS) contributes a great amount to the protein diversity found in the human body, by selectively using different combinations of exons of the same gene under certain circumstances. One particular type of AS are the alternative first exons (AFEs), which can have consequences far beyond the fine-tuning of protein functions. For example, AFEs may change the N-terminal of proteins thus direct them to different cellular compartments, and maybe causing a disease or an inconvinient effect in some tissue, depending on the function and activity of this protein. 


Protein MPV17 is an example of a protein in which there is an AF splicing event. It is a mitochondrial inner membrane protein, expressed in human pancreas, kidney, muscle, liver, lung, placenta, brain and heart. A loss of function of this protein has been linked to cause loss of mitochondrial DNA and oxidative phosphorylation failure.

![mpv17](https://user-images.githubusercontent.com/58266977/82664173-70526500-9c31-11ea-8267-ebed8bdcb37f.png)

In the blue tracks at the bottom we can see that this protein has 7 different isoforms. The RNA-seq track indicates we only have expression of some of these isoforms. In both tissues we have the same shape of this track. In the ATACseq the peaks for brain tissue have a little more intensity, and the reverse happens in the CHIP-seq track. This indicates that the expression of this gene in brain is higher or it should be based in these peaks.

Another example is the protein Synaptojanin-2-binding protein (SYNJ2BP).

![synapto](https://user-images.githubusercontent.com/58266977/82670212-fa53fb00-9c3c-11ea-91e6-d02fdc981674.png)

It appears to have five isoforms, but not separated by introns like the previous example. In the RNA-seq we have the same expression as well as in the ATAC-seq. However all this, in the CHIP-seq track the liver one has more intensity than the brain one, meaning the equal expression comes from something else than the chromatin interaction on brain. 