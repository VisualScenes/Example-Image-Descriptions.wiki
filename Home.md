<html xmlns="http://www.w3.org/1999/xhtml">
<head>
<meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
<link rel="stylesheet" type="text/css" href="styles.css" />
</head>
<body>
<h2>Examples of System Outputs</h2>
<p>
Below are example outputs of our syntax-based SMT models (Dependency and Constituency) and comparison models. 
We used the <a href="http://mscoco.org/">Microsoft COCO Captions dataset</a> [1] as training and testing data. 
The ranks denote relative ranks (1 is best) and were obtained from human annotators using Amazon's MT. 
</p>

    <table>
        <thead>
            <tr>
                <td class="first-col">MS COCO 2015 Test Images</td>
                <th scope="col" colspan="2" abbr="Example 1">
		<img width='150px' height='180px' src="https://raw.githubusercontent.com/VisualScenes/Example-Image-Descriptions/master/images/COCO_test2015_000000143004.jpg">
		</th>
                <th scope="col" colspan="2" abbr="Example 2">
		<img width='150px' height='180px' src="https://raw.githubusercontent.com/VisualScenes/Example-Image-Descriptions/master/images/COCO_test2015_000000560036.jpg">
		</th>
                <th scope="col" colspan="2" abbr="Example 3">
		<img width='150px' height='180px' src="https://raw.githubusercontent.com/VisualScenes/Example-Image-Descriptions/master/images/COCO_test2015_000000196058.jpg">
		</th>    
            </tr>
        </thead>    
        <tbody>
	    <tr class="rank">
		<th scope="row"></th>
                <td>Rank</td>
                <td>Output</td>
                <td>Rank</td>
                <td>Output</td>
                <td>Rank</td>
                <td>Output</td>
            </tr>
            <tr>
                <th scope="row" class="model">Template</th>
                <td class="rank-col">5</td>
                <td>a couch has a couch</td>
                <td class="rank-col">4</td>
                <td>a dog has a frisbee</td>
                <td class="rank-col">5</td>
                <td>a zebra is eating a zebra</td>
            </tr>
            <tr class="odd">
                <th scope="row" class="model">Tuples</th>
                <td class="rank-col">4</td>
                <td>the room has a couch</td>
                <td class="rank-col">3</td>
                <td>a dog holding a frisbee</td>
                <td class="rank-col">3</td>
                <td>two zebras eating grass</td>
            </tr>
            <tr>
                <th scope="row" class="model">Dependency</th>
                <td class="rank-col">1</td>
                <td>a dog sitting on a couch</td>
                <td class="rank-col">3</td>
                <td>a dog holding a frisbee</td>
                <td class="rank-col">2</td>
                <td>zebras standing in a field</td>
            </tr>
            <tr class="odd">
                <th scope="row" class="model">Constituency</th>
                <td class="rank-col">2</td>
                <td>dog laying on a couch</td>
                <td class="rank-col">2</td>
                <td>a dog catching a frisbee</td>
                <td class="rank-col">1</td>
                <td>zebras are standing in a field</td>
            </tr>
            <tr>
                <th scope="row" class="model">Human</th>
                <td class="rank-col">3</td>
                <td>a dog is looking at something</td>
                <td class="rank-col">2</td>
                <td>a dog catching a frisbee in its mouth</td>
                <td class="rank-col">4</td>
                <td>a herd of zebra standing in a safari</td>
            </tr>
	    <!-- Example block 2 -->
	    <tr>
                <td class="first-col">MS COCO 2015 Test Images</td>
                <th scope="col" colspan="2" abbr="Computer Model 1">
		<img width='150px' height='180px' src="https://raw.githubusercontent.com/VisualScenes/Example-Image-Descriptions/master/images/COCO_test2015_000000172042.jpg">
		</th>
                <th scope="col" colspan="2" abbr="Computer Model 2">
		<img width='150px' height='180px' src="https://raw.githubusercontent.com/VisualScenes/Example-Image-Descriptions/master/images/COCO_test2015_000000185312.jpg">
		</th>
                <th scope="col" colspan="2" abbr="Computer Model 3">
		<img width='150px' height='180px' src="https://raw.githubusercontent.com/VisualScenes/Example-Image-Descriptions/master/images/COCO_test2015_000000096247.jpg">
		</th>    
            </tr>
	    <tr class="rank">
		<th scope="row"></th>
                <td>Rank</td>
                <td>Output</td>
                <td>Rank</td>
                <td>Output</td>
                <td>Rank</td>
                <td>Output</td>
            </tr>
            <tr>
                <th scope="row" class="model">Template</th>
                <td class="rank-col">2</td>
                <td>a person is above a bed</td>
                <td class="rank-col">2</td>
                <td>an airplane is near a car</td>
                <td class="rank-col">3</td>
                <td>a tv is near a cat</td>
            </tr>
            <tr class="odd">
                <th scope="row" class="model">Tuples</th>
                <td class="rank-col">5</td>
                <td>a man sitting in bed</td>
                <td class="rank-col">5</td>
                <td>a airplane sitting on a street</td>
                <td class="rank-col">4</td>
                <td>a tv sitting on top</td>
            </tr>
            <tr>
                <th scope="row" class="model">Dependency</th>
                <td class="rank-col">3</td>
                <td>a man sitting on a bed</td>
                <td class="rank-col">3</td>
                <td>a airplane parked next to a car</td>
                <td class="rank-col">2</td>
                <td>a cat sitting next to a tv</td>
            </tr>
            <tr class="odd">
                <th scope="row" class="model">Constituency</th>
                <td class="rank-col">4</td>
                <td>a girl is sitting on a bed</td>
                <td class="rank-col">4</td>
                <td>a airplane parked next to a car</td>
                <td class="rank-col">5</td>
                <td>a cat that is looking at a television</td>
            </tr>
            <tr>
                <th scope="row" class="model">Human</th>
                <td class="rank-col">1</td>
                <td>a man bounces on the bed</td>
                <td class="rank-col">1</td>
                <td>a large plane with a red tail</td>
                <td class="rank-col">1</td>
                <td>a cat is showing its back to a tv screen</td>
            </tr>
	    <!-- Example Block 3 -->
	    <tr>
                <td class="first-col">MS COCO 2015 Test Images</td>
                <th scope="col" colspan="2" abbr="Computer Model 1">
		<img width='150px' height='180px' src="https://raw.githubusercontent.com/VisualScenes/Example-Image-Descriptions/master/images/COCO_test2015_000000078343.jpg">
		</th>
                <th scope="col" colspan="2" abbr="Computer Model 2">
		<img width='150px' height='180px' src="https://raw.githubusercontent.com/VisualScenes/Example-Image-Descriptions/master/images/COCO_test2015_000000566624.jpg">
		</th>
                <th scope="col" colspan="2" abbr="Computer Model 3">
		<img width='150px' height='180px' src="https://raw.githubusercontent.com/VisualScenes/Example-Image-Descriptions/master/images/COCO_test2015_000000406163.jpg">
		</th>    
            </tr>
	    <tr class="rank">
		<th scope="row"></th>
                <td>Rank</td>
                <td>Output</td>
                <td>Rank</td>
                <td>Output</td>
                <td>Rank</td>
                <td>Output</td>
            </tr>
            <tr>
                <th scope="row" class="model">Template</th>
                <td class="rank-col">2</td>
                <td>a refrigerator is below a microwave</td>
                <td class="rank-col">1</td>
                <td>a tv is near a laptop</td>
                <td class="rank-col"></td>
                <td>a tie is near a pizza</td>
            </tr>
            <tr class="odd">
                <th scope="row" class="model">Tuples</th>
                <td class="rank-col">4</td>
                <td>a refrigerator sits in a kitchen</td>
                <td class="rank-col">5</td>
                <td>a tv sitting on top</td>
                <td class="rank-col"></td>
                <td>a man holding a pizza</td>
            </tr>
            <tr>
                <th scope="row" class="model">Dependency</th>
                <td class="rank-col">3</td>
                <td>a refrigerator sits in a kitchen</td>
                <td class="rank-col">3</td>
                <td>a tv sitting on a desk</td>
                <td class="rank-col"></td>
                <td>a man eating pizza</td>
            </tr>
            <tr class="odd">
                <th scope="row" class="model">Constituency</th>
                <td class="rank-col">5</td>
                <td>a kitchen counter</td>
                <td class="rank-col">2</td>
                <td>a laptop on a desk</td>
                <td class="rank-col"></td>
                <td>a man eating pizza</td>
            </tr>
            <tr>
                <th scope="row" class="model">Human</th>
                <td class="rank-col">1</td>
                <td>a brown refrigerator sits up against a wall</td>
                <td class="rank-col">4</td>
                <td>a compilation of pictures creating a room</td>
                <td class="rank-col"></td>
                <td>a calzone or oval pizza with cheese, ham and bacon</td>
            </tr>
        </tbody>
    </table>  
<p>
[1] Xinlei Chen, Hao Fang, Tsung-Yi Lin, Ramakrishna Vedantam, Saurabh Gupta, Piotr Dollar, C. Lawrence Zitnick. 2015. Microsoft COCO Captions: Data Collection and Evaluation Server. <a href="https://arxiv.org/abs/1504.00325">arxiv</>


</p>
</body>
</html>
