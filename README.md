# Enhnancer_Identification_HOMER

본 연구는 mus musculs의 존재하는 Mrex, Dhx29 두 유전자의 관계를 정립하기 위해 진행한다.
사전 연구에서 Mtrex의 intragenic enhancer를 shRNA로 억제하자 Mtrex의 발현은 억제되고 Dhx29의 발현은 증가함이 보였다.
두 유전자는 유전자간 거리가 매우 좁고 같은 프로모터를 공유하는것으로 보이는데, 이를 바탕으로 하여 Dhx29에 대한 enhancer를 shRNA로 억제한다면 반대로 Mtrex의 발현이 억제될 것이라 예상된다.

이를 위해 Dhx29의 enhancer를 찾는것이 우선 목표이며, 이를 위해서 ATAC, H3K4me1, H3K4me3, H3K27ac, nascent RNA-seq데이터를 활용하려고 한다.
사용하는 tool은 trim_galore, bowtie2, samtools, sambamba, HOMER, macs3 등이 있다.

사용하는 데이터 목록 : 
mRNA-seq : SRR7895909 PAIRED illuminaHiSeq2500

H3K4me1 : SRR7895915 PARIED illuminaHiSeq2500

H3K4me3 : SRR7895917 PARIED illuminaHiSeq2500

H3K27ac : SRR7895919 PARIED illuminaHiSeq2500

ATAC : SRR7895951 PAIRED illuminaHiSeq4000

ChIP-seq input : SRR7895931 PAIRED illuminaHiSeq2500

