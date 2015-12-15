Welcome to the B2GTTbar wiki!


python NtupleReader_fwlite.py --files FileLists/B2GanaFWv8p4/FileList_ZprimeToTT_M-1250_W-125_miniv2_B2Gv8p4_25ns.txt --selection 2 --writeTree --quickSelect --minAK8Pt 350 --isMC --outname=testZp.root --maxevents 1000


Feed data and ttbar MC Trees to:
https://github.com/cmsb2g/B2GTTbar/blob/master/test/antiTagAndProbeFromTree.py

Divide and subtract:
https://github.com/cmsb2g/B2GTTbar/blob/master/test/MakeMistag_SubtractAndDivideAntiTag.cc

Estimate background:
https://github.com/cmsb2g/B2GTTbar/blob/master/test/bkgdEst.py