Here is a simple tutorial on getting [Tika Similarity](http://github.com/chrismattmann/tika-similarity/) working with your project. Note this has been tested on Python 3.8.4 and Python 2.7.18 with PyEnv on the mac and also validated on Kubuntu Focus using the same Python versions. 


# Pre-requisites

1. Assumption is that you are using the Pixstory dataset, which is 95k rows, along with 11 columns. Any CSV/TSV dataset converted to JSON using the [ETLLib](https://github.com/chrismattmann/etllib/wiki/Simple-ETLLib-Tutorial) process will do.


# Steps

1. First step, read this: you will want to split your 95k JSON dataset up into 100-file chunks. There are scripts there for Linux and Mac: [here](https://stackoverflow.com/questions/29116212/split-a-folder-into-multiple-subfolders-in-terminal-bash-script).


Chris Mattmann
:twitter-verified:  [11 months ago](https://uscdatascience.slack.com/archives/C04JM790KHS/p1678311280008989?thread_ts=1678311209.289409&cid=C04JM790KHS)
I went ahead and turned the Mac version into a script: here was the result
(dsci550-py384) mattmann@MT-310349 splits % ls
dir_001		dir_008		dir_015		dir_022		dir_029		dir_036		dir_043		dir_050		dir_057		dir_064		dir_071		dir_078		dir_085		dir_092		dir_099
dir_002		dir_009		dir_016		dir_023		dir_030		dir_037		dir_044		dir_051		dir_058		dir_065		dir_072		dir_079		dir_086		dir_093		dir_100
dir_003		dir_010		dir_017		dir_024		dir_031		dir_038		dir_045		dir_052		dir_059		dir_066		dir_073		dir_080		dir_087		dir_094		split_files.sh
dir_004		dir_011		dir_018		dir_025		dir_032		dir_039		dir_046		dir_053		dir_060		dir_067		dir_074		dir_081		dir_088		dir_095
dir_005		dir_012		dir_019		dir_026		dir_033		dir_040		dir_047		dir_054		dir_061		dir_068		dir_075		dir_082		dir_089		dir_096
dir_006		dir_013		dir_020		dir_027		dir_034		dir_041		dir_048		dir_055		dir_062		dir_069		dir_076		dir_083		dir_090		dir_097
dir_007		dir_014		dir_021		dir_028		dir_035		dir_042		dir_049		dir_056		dir_063		dir_070		dir_077		dir_084		dir_091		dir_098


Chris Mattmann
:twitter-verified:  [11 months ago](https://uscdatascience.slack.com/archives/C04JM790KHS/p1678311315652139?thread_ts=1678311209.289409&cid=C04JM790KHS)
With that done, you will need to git clone http://github.com/chrismattmann/tika-similarity Even if you did this before grab the latest since I've made some updates that should fix any Py2/3 issues


Chris Mattmann
:twitter-verified:  [11 months ago](https://uscdatascience.slack.com/archives/C04JM790KHS/p1678311323808739?thread_ts=1678311209.289409&cid=C04JM790KHS)
once you've checked out tika-similarity you will need to go into the folder and install 2 things. First, you should make sure you have tika-python==2.6..0 installed, and also the latest version of editdistance. Those are the only 2 pip dependencies you will need. (edited) 


Chris Mattmann
:twitter-verified:  [11 months ago](https://uscdatascience.slack.com/archives/C04JM790KHS/p1678311418336859?thread_ts=1678311209.289409&cid=C04JM790KHS)
So, the first step is to run through each of the pipelines for {jaccard, edit, and cosine} similarity. NOTE. YOU DONT NEED TO RUN THESE PIPELINES THROUGH ALL 95K FILES The key thing to take away is to grab some subset of the files, even 100 at a time, and run them through the pipeline, and then look at the visualizations and perform some analysis.
:+1:
1



Chris Mattmann
:twitter-verified:  [11 months ago](https://uscdatascience.slack.com/archives/C04JM790KHS/p1678311435267969?thread_ts=1678311209.289409&cid=C04JM790KHS)
I'll illustrate the commands to do this, and then it will become a bit repetitive, so bear with me.


Chris Mattmann
:twitter-verified:  [11 months ago](https://uscdatascience.slack.com/archives/C04JM790KHS/p1678312314864049?thread_ts=1678311209.289409&cid=C04JM790KHS)
FOR JACCARD SIMILARITY, read on:


Chris Mattmann
:twitter-verified:  [11 months ago](https://uscdatascience.slack.com/archives/C04JM790KHS/p1678312336656229?thread_ts=1678311209.289409&cid=C04JM790KHS)
(dsci550-py384) mattmann@MT-310349 data % python ../jaccard_similarity.py --inputDir splits/dir_001 --outCSV jaccard.csv
Accepting all MIME Types.....
(dsci550-py384) mattmann@MT-310349 data % ls
jaccard.csv	splits


Chris Mattmann
:twitter-verified:  [11 months ago](https://uscdatascience.slack.com/archives/C04JM790KHS/p1678312409326549?thread_ts=1678311209.289409&cid=C04JM790KHS)
(dsci550-py384) mattmann@MT-310349 data % python ../edit-cosine-circle-packing.py --inputCSV jaccard.csv --cluster 2
[
  {
    "children": [
      {
        "name": "splits/dir_001/002289d6-adcd-4fc5-b99a-3c2b583bb4f7.json 0.6363636363636364",
        "size": "0.6363636363636364"
      },
... lots of output ...
"name": "cluster 2"
  }
]
(dsci550-py384) mattmann@MT-310349 data % ls
circle.json	jaccard.csv	splits


Chris Mattmann
:twitter-verified:  [11 months ago](https://uscdatascience.slack.com/archives/C04JM790KHS/p1678312434086369?thread_ts=1678311209.289409&cid=C04JM790KHS)
(dsci550-py384) mattmann@MT-310349 data % python ../edit-cosine-cluster.py --inputCSV jaccard.csv --cluster 2
[
  {
    "children": [
... lots of output...
"name": "cluster 2"
  }
]
(dsci550-py384) mattmann@MT-310349 data % ls
circle.json	clusters.json	jaccard.csv	splits


Chris Mattmann
:twitter-verified:  [11 months ago](https://uscdatascience.slack.com/archives/C04JM790KHS/p1678312469906399?thread_ts=1678311209.289409&cid=C04JM790KHS)
(dsci550-py384) mattmann@MT-310349 data % python ../generateLevelCluster.py
(dsci550-py384) mattmann@MT-310349 data % ls
circle.json		clusters.json		jaccard.csv		levelCluster.json	splits
(dsci550-py384) mattmann@MT-310349 data %


Chris Mattmann
:twitter-verified:  [11 months ago](https://uscdatascience.slack.com/archives/C04JM790KHS/p1678312497330259?thread_ts=1678311209.289409&cid=C04JM790KHS)
(dsci550-py384) mattmann@MT-310349 data % cp -R ../../etllib/html/* .
(dsci550-py384) mattmann@MT-310349 data % ls
circle.json		circlepacking.html	cluster-d3.html		clusters.json		jaccard.csv		levelCluster-d3.html	levelCluster.json	splits
(dsci550-py384) mattmann@MT-310349 data %


Chris Mattmann
:twitter-verified:  [11 months ago](https://uscdatascience.slack.com/archives/C04JM790KHS/p1678312509281159?thread_ts=1678311209.289409&cid=C04JM790KHS)
NOTE in the above replace ../../etllib with /path/to/etllib


Chris Mattmann
:twitter-verified:  [11 months ago](https://uscdatascience.slack.com/archives/C04JM790KHS/p1678312519427499?thread_ts=1678311209.289409&cid=C04JM790KHS)
now you are ready to display your clusters from the Jaccard pipeline


Chris Mattmann
:twitter-verified:  [11 months ago](https://uscdatascience.slack.com/archives/C04JM790KHS/p1678312569585689?thread_ts=1678311209.289409&cid=C04JM790KHS)
to do this you will use Python SimpleHTTP Server. If you are using Python2, you will use:
python -mSimpleHTTPServer <port>
if you are using Python3 you will use:
python -mhttp.server <port>
So since I am assuming Python 3.8.4 for this guide, do this


Chris Mattmann
:twitter-verified:  [11 months ago](https://uscdatascience.slack.com/archives/C04JM790KHS/p1678312587690429?thread_ts=1678311209.289409&cid=C04JM790KHS)
(dsci550-py384) mattmann@MT-310349 data % python -mhttp.server 8082
Serving HTTP on :: port 8082 (http://[::]:8082/) ...


Chris Mattmann
:twitter-verified:  [11 months ago](https://uscdatascience.slack.com/archives/C04JM790KHS/p1678312619015909?thread_ts=1678311209.289409&cid=C04JM790KHS)
(this fires up a server on port 8082, so then visit http://localhost:8082/levelCluster-d3.html )


Chris Mattmann
:twitter-verified:  [11 months ago](https://uscdatascience.slack.com/archives/C04JM790KHS/p1678312789537719?thread_ts=1678311209.289409&cid=C04JM790KHS)
image.png
 
image.png
:eyes:
1



Chris Mattmann
:twitter-verified:  [11 months ago](https://uscdatascience.slack.com/archives/C04JM790KHS/p1678312834243819?thread_ts=1678311209.289409&cid=C04JM790KHS)
Behold! OK, so now you've gone through ONE pipeline. You can use this as a template for the rest of the pipelines. What I did was try different 100 file subsets, using different pipelines (e.g., one with Jaccard, one with EDIT, and one with Cosine) and compare them. It's important to compare the same subsets, and so on


Chris Mattmann
:twitter-verified:  [11 months ago](https://uscdatascience.slack.com/archives/C04JM790KHS/p1678312847743889?thread_ts=1678311209.289409&cid=C04JM790KHS)
OK, so how would we do the edit distance version of this? Here you go ....


Chris Mattmann
:twitter-verified:  [11 months ago](https://uscdatascience.slack.com/archives/C04JM790KHS/p1678312903389709?thread_ts=1678311209.289409&cid=C04JM790KHS)
The first step is to save these current JSONs and so forth, and the Jaccard CSV. So I create a folder to save the pipeline results


Chris Mattmann
:twitter-verified:  [11 months ago](https://uscdatascience.slack.com/archives/C04JM790KHS/p1678312924719939?thread_ts=1678311209.289409&cid=C04JM790KHS)
(dsci550-py384) mattmann@MT-310349 data % mkdir jaccard
(dsci550-py384) mattmann@MT-310349 data % mv *.json jaccard.csv jaccard
(dsci550-py384) mattmann@MT-310349 data % ls                                   
circlepacking.html	cluster-d3.html		jaccard			levelCluster-d3.html	splits
(dsci550-py384) mattmann@MT-310349 data % ls jaccard 
circle.json		clusters.json		jaccard.csv		levelCluster.json
(dsci550-py384) mattmann@MT-310349 data % 


Chris Mattmann
:twitter-verified:  [11 months ago](https://uscdatascience.slack.com/archives/C04JM790KHS/p1678313039757399?thread_ts=1678311209.289409&cid=C04JM790KHS)
OK here comes the pipeline. See if you spot the similarities


Chris Mattmann
:twitter-verified:  [11 months ago](https://uscdatascience.slack.com/archives/C04JM790KHS/p1678313042678979?thread_ts=1678311209.289409&cid=C04JM790KHS)
(dsci550-py384) mattmann@MT-310349 data % python ../edit-value-similarity.py --inputDir splits/dir_001 --outCSV edit.csv
Accepting all MIME Types.....
(dsci550-py384) mattmann@MT-310349 data % ls
circlepacking.html	cluster-d3.html		edit.csv		jaccard			levelCluster-d3.html	splits
(dsci550-py384) mattmann@MT-310349 data % 


Chris Mattmann
:twitter-verified:  [11 months ago](https://uscdatascience.slack.com/archives/C04JM790KHS/p1678313105337279?thread_ts=1678311209.289409&cid=C04JM790KHS)
(dsci550-py384) mattmann@MT-310349 data % python ../edit-cosine-circle-packing.py --inputCSV edit.csv --cluster 0

...lots of output ...

        "children": [
            {
                "name": "splits/dir_001/00a42665-d719-48d2-9113-b6c68dc50f6b.json  0.75",
                "size": "0.75"
            }
        ],
        "name": "cluster 98"
    }
]
(dsci550-py384) mattmann@MT-310349 data % ls
circle.json		circlepacking.html	cluster-d3.html		edit.csv		jaccard			levelCluster-d3.html	splits
(dsci550-py384) mattmann@MT-310349 data % 


Chris Mattmann
:twitter-verified:  [11 months ago](https://uscdatascience.slack.com/archives/C04JM790KHS/p1678313153409699?thread_ts=1678311209.289409&cid=C04JM790KHS)
(dsci550-py384) mattmann@MT-310349 data % python ../edit-cosine-cluster.py --inputCSV edit.csv --cluster 2

...lots of output...

(dsci550-py384) mattmann@MT-310349 data % ls
circle.json		circlepacking.html	cluster-d3.html		clusters.json		edit.csv		jaccard			levelCluster-d3.html	splits
(dsci550-py384) mattmann@MT-310349 data % 


Chris Mattmann
:twitter-verified:  [11 months ago](https://uscdatascience.slack.com/archives/C04JM790KHS/p1678313182659469?thread_ts=1678311209.289409&cid=C04JM790KHS)
(dsci550-py384) mattmann@MT-310349 data % python ../generateLevelCluster.py 
(dsci550-py384) mattmann@MT-310349 data % ls
circle.json		circlepacking.html	cluster-d3.html		clusters.json		edit.csv		jaccard			levelCluster-d3.html	levelCluster.json	splits
(dsci550-py384) mattmann@MT-310349 data % 


Chris Mattmann
:twitter-verified:  [11 months ago](https://uscdatascience.slack.com/archives/C04JM790KHS/p1678313214133069?thread_ts=1678311209.289409&cid=C04JM790KHS)
now view the clusters for EDIT distance!
python -mhttp.server 8082
Serving HTTP on :: port 8082 (http://[::]:8082/) ...


Chris Mattmann
:twitter-verified:  [11 months ago](https://uscdatascience.slack.com/archives/C04JM790KHS/p1678313228123369?thread_ts=1678311209.289409&cid=C04JM790KHS)
http://localhost:8082/levelCluster-d3.html


Chris Mattmann
:twitter-verified:  [11 months ago](https://uscdatascience.slack.com/archives/C04JM790KHS/p1678313396833399?thread_ts=1678311209.289409&cid=C04JM790KHS)
image.png
 
image.png


Ara Nazari
  [11 months ago](https://uscdatascience.slack.com/archives/C04JM790KHS/p1678315044586299?thread_ts=1678311209.289409&cid=C04JM790KHS)
Thank you for all of the help 
[@Chris Mattmann](https://uscdatascience.slack.com/team/U1AMKPQQ1)
 . I'm wondering if we should focus on the mid term and do this after?


Chris Mattmann
:twitter-verified:  [11 months ago](https://uscdatascience.slack.com/archives/C04JM790KHS/p1678315045899009?thread_ts=1678311209.289409&cid=C04JM790KHS)
OK, now I will show you for cosine similarity. Remember, the first thing to do is first SAVE your old JSONs for editdistance


Chris Mattmann
:twitter-verified:  [11 months ago](https://uscdatascience.slack.com/archives/C04JM790KHS/p1678315077327199?thread_ts=1678311209.289409&cid=C04JM790KHS)
stand by, 
[@Ara Nazari](https://uscdatascience.slack.com/team/U04JJFDSW9L)
 please let me finish then I'll comment on that. Thank you.
:+1:
1



Ara Nazari
  [11 months ago](https://uscdatascience.slack.com/archives/C04JM790KHS/p1678315288424169?thread_ts=1678311209.289409&cid=C04JM790KHS)
Also 
[@Chris Mattmann](https://uscdatascience.slack.com/team/U1AMKPQQ1)
 please let us know what the auto generated "similarity-scores.txt" does


Chris Mattmann
:twitter-verified:  [11 months ago](https://uscdatascience.slack.com/archives/C04JM790KHS/p1678315852074599?thread_ts=1678311209.289409&cid=C04JM790KHS)
sure, I'll finish with that.


Chris Mattmann
:twitter-verified:  [11 months ago](https://uscdatascience.slack.com/archives/C04JM790KHS/p1678315865580849?thread_ts=1678311209.289409&cid=C04JM790KHS)
OK, so for COSINE SIMILARITY .... here's how you do it.


Chris Mattmann
:twitter-verified:  [11 months ago](https://uscdatascience.slack.com/archives/C04JM790KHS/p1678316144758269?thread_ts=1678311209.289409&cid=C04JM790KHS)
(dsci550-py384) mattmann@MT-310349 data % ls
circlepacking.html	cluster-d3.html		editdistance		jaccard			levelCluster-d3.html	splits
(dsci550-py384) mattmann@MT-310349 data % 


Chris Mattmann
:twitter-verified:  [11 months ago](https://uscdatascience.slack.com/archives/C04JM790KHS/p1678316508611659?thread_ts=1678311209.289409&cid=C04JM790KHS)
(dsci550-py384) mattmann@MT-310349 data % python ../cosine_similarity.py --inputDir splits/dir_001 --outCSV cosine.csv
Accepting all MIME Types.....
(dsci550-py384) mattmann@MT-310349 data % ls
circlepacking.html	cluster-d3.html		cosine.csv		editdistance		jaccard			levelCluster-d3.html	splits
(dsci550-py384) mattmann@MT-310349 data % 


Chris Mattmann
:twitter-verified:  [11 months ago](https://uscdatascience.slack.com/archives/C04JM790KHS/p1678316577388129?thread_ts=1678311209.289409&cid=C04JM790KHS)
(dsci550-py384) mattmann@MT-310349 data % python ../edit-cosine-circle-packing.py --inputCSV cosine.csv --cluster 2

...lots of output ...


Chris Mattmann
:twitter-verified:  [11 months ago](https://uscdatascience.slack.com/archives/C04JM790KHS/p1678316591353009?thread_ts=1678311209.289409&cid=C04JM790KHS)
(dsci550-py384) mattmann@MT-310349 data % ls
circle.json		circlepacking.html	cluster-d3.html		cosine.csv		editdistance		jaccard			levelCluster-d3.html	splits
(dsci550-py384) mattmann@MT-310349 data % 


Chris Mattmann
:twitter-verified:  [11 months ago](https://uscdatascience.slack.com/archives/C04JM790KHS/p1678316640566559?thread_ts=1678311209.289409&cid=C04JM790KHS)
(dsci550-py384) mattmann@MT-310349 data % python ../edit-cosine-cluster.py --inputCSV cosine.csv --cluster 2

...lots of output...

(dsci550-py384) mattmann@MT-310349 data % ls
circle.json		circlepacking.html	cluster-d3.html		clusters.json		cosine.csv		editdistance		jaccard			levelCluster-d3.html	splits
(dsci550-py384) mattmann@MT-310349 data % 


Chris Mattmann
:twitter-verified:  [11 months ago](https://uscdatascience.slack.com/archives/C04JM790KHS/p1678316658859329?thread_ts=1678311209.289409&cid=C04JM790KHS)
(dsci550-py384) mattmann@MT-310349 data % python ../generateLevelCluster.py 
(dsci550-py384) mattmann@MT-310349 data % ls
circle.json		circlepacking.html	cluster-d3.html		clusters.json		cosine.csv		editdistance		jaccard			levelCluster-d3.html	levelCluster.json	splits
(dsci550-py384) mattmann@MT-310349 data % 


Chris Mattmann
:twitter-verified:  [11 months ago](https://uscdatascience.slack.com/archives/C04JM790KHS/p1678316668623579?thread_ts=1678311209.289409&cid=C04JM790KHS)
OK now you are ready to visualize your cosine similarity clusters!


Chris Mattmann
:twitter-verified:  [11 months ago](https://uscdatascience.slack.com/archives/C04JM790KHS/p1678316686496849?thread_ts=1678311209.289409&cid=C04JM790KHS)
python -mhttp.server 8082
Serving HTTP on :: port 8082 (http://[::]:8082/) ...


Chris Mattmann
:twitter-verified:  [11 months ago](https://uscdatascience.slack.com/archives/C04JM790KHS/p1678316849658419?thread_ts=1678311209.289409&cid=C04JM790KHS)
image.png
 
image.png




Chris Mattmann
:twitter-verified:  [11 months ago](https://uscdatascience.slack.com/archives/C04JM790KHS/p1678316885242439?thread_ts=1678311209.289409&cid=C04JM790KHS)
OK, now save your cosine pipeline by copying the cosine.csv and *.json files into the cosine directory and you are done with all 3 pipelines. You can now rotate, and use different subsets of the original 95k and see how the results change.


Chris Mattmann
:twitter-verified:  [11 months ago](https://uscdatascience.slack.com/archives/C04JM790KHS/p1678316927557879?thread_ts=1678311209.289409&cid=C04JM790KHS)
(dsci550-py384) mattmann@MT-310349 data % mkdir cosine
(dsci550-py384) mattmann@MT-310349 data % mv *.json cosine.csv cosine
(dsci550-py384) mattmann@MT-310349 data % ls
circlepacking.html	cluster-d3.html		cosine			editdistance		jaccard			levelCluster-d3.html	splits


Ara Nazari
  [11 months ago](https://uscdatascience.slack.com/archives/C04JM790KHS/p1678520287214279?thread_ts=1678311209.289409&cid=C04JM790KHS)
[@Chris Mattmann](https://uscdatascience.slack.com/team/U1AMKPQQ1)
 Some of my cosine similarity csv output files have 9500 lines, some of a lot less. Shouldn't they all have 10,000 lines if the split directories have 100 files?


Ara Nazari
  [11 months ago](https://uscdatascience.slack.com/archives/C04JM790KHS/p1678520401629349?thread_ts=1678311209.289409&cid=C04JM790KHS)
Actually they should have 9900 lines (100x99) which some of mine have


Chris Mattmann
:twitter-verified:  [11 months ago](https://uscdatascience.slack.com/archives/C04JM790KHS/p1678551894016249?thread_ts=1678311209.289409&cid=C04JM790KHS)
correct, this is the pairwise distance measurement. This has to do with the way the distance measurement computes the similarity. You should be prepared to discuss this in your report. THanks.