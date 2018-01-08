**Downloads:**
<span class="publ-linklist">
    [<a href="/Microsoft/EdgeML/wiki/files/RobustPCAPaper.pdf">PDF</a>]
    [<a href="/Microsoft/EdgeML/wiki/files/RobustPCACode.zip">Matlab ZIP</a>]
    [<a href="https://github.com/andrewssobral/lrslibrary/tree/master/algorithms/mc/PG-RMC">More Code</a>]
    [<a href="/Microsoft/EdgeML/wiki/files/RobustPCACOLTPoster.pdf">Poster</a>]
    [<a href="/Microsoft/EdgeML/wiki/files/RobustPCACOLTSlides.pptx">COLT 2017 Slides</a>]
</span>


Robust Principal Components Analysis (Robust PCA) is a general-purpose anomaly detection algorithm that can be deployed in tiny iot devices.


PCA-based outlier or anomaly detection algorithm is an unsupervised learning algorithm, that tries to model the “normal” class by a linear subspace. At prediction time, the points that are “distant” from the subspace are detected as anomalies. In many cases, training with anomalies (outliers) in the (unlabeled) training data might lead to learning wrong detection models. Robust PCA iteratively learns the linear subspace as well as identifies the anomalies in the training data - thereby removing the detected anomalies, and retraining with each iteration. This makes the method suited for anomaly detection in iot scenarios where labeling comes at the cost of expert’s time and labor - no pre-processing of training data is required. 


The model size is controlled by a single hyperparameter ‘k’ (dimension of the linear subspace). The prediction time is very fast, similar to the case of [ProtoNN](/Microsoft/EdgeML/wiki/ProtoNN/). 

Refer to our [paper](/Microsoft/EdgeML/wiki/files/RobustPCAPaper.pdf), where precise theoretical guarantees are developed; the iterative algorithm provably converges to the true subspace of the normal class, despite the presence of a constant fraction of outliers (anomalies) in the training data.
