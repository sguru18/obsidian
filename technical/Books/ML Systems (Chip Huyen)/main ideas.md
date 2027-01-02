done!

ch11: the human side of machine learning
- ensure UX is good
- she writes that the generalist data scientist is unrealistic for many, to know both about ML algos and prob and stats but also containerization and distributed processing and stuff. i'm the goat though so it's no worries
- Netflix has a model where specialists who own a part of the project build tools to automate their jobs, so data scientists can own the whole process. this is quite funny to me at first, I wonder how well it works
- the strava case study is very interesting, they unintentionally released information potentially compromising military locations. but it's so hard to think of this as a developer at strava or something. from their pov the user defined privacy zones feature should solve this exact problem. but it's useless if no one used it. reading and turning these options off has to be built into the UX I guess. like having their first activities not sharable or not path-recordable by default so they have to turn those on and find out why they're disabled to start with. but so inconvenient
- interesting: "The idea behind differential privacy is that if the effect of making an arbitrary single substitution in the database is small enough, the query result cannot be used to infer much about any single individual, and therefore provides privacy."
- compression disproportionately affects underrepresented features
- evaluate early, a study from NASA shows that the cost of errors grows by an order of magnitude as project lifecycles progress

ch10: infrastructure + tooling for MLOps
- bringing ml to prod is dependent on infra more than anything else
- fb in 2014 was generating 4mil gb of data per day. that's insane
- infra = {storage + compute, resource management (schedule + manage workflows), ML platform (monitoring tools), dev environment}
- FLOP utilization rate is perhaps the most important evaluation for a workload
- talked about cloud vs local for storage + compute + dev env. and standardization of dev env
- docker image is the result of running all of the instruction in a Dockerfile, running this image gives you a Docker container. 
	- dockerfile = recipe to make a mold (image), with which you can create many instances (containers)
	- docker compose can manage different containers if they're all on the same host
	- kubernetes (an orchestrator) is needed when containers run on their own hosts
- scheduler = when to run jobs, usually used for periodical jobs whereas orchestrator = where to get the resources, usually used for server that responds to requests
- there are a few generations of schedulers, i.e. Airflow --> Prefect + Argo --> Metaflow + Kubeflow. last gen notably abstracts away dev vs prod
- feature stores are not very developed nor consolidated as other parts of the stack, many companies just make their own
- build vs buy decision obviously important here
- 

ch9: continual learning and test in production
- stateful training = model starts from a checkpoint and continues training on new data
- usually data iteration, not model iteration most useful when you need quick adaptations to large, rare events
- needs fresh data access and potentially streaming services even for microbatches bc time to upload and pull from warehouse might be substantial. labeling can be costly in time as well if at all possible like some natural labels require time. also evaluation i.e. need sufficient number of fraud transactions to occur to A/B test new model
- difference between automated stateful retraining + continual learning is automatic detection of the points at which retraining needs to occur instead of using a set schedule
- how often to update your models is largely answered by how much value is gained by the model being on fresher data. intuitive 
- shadow deployment is cracked, deploy new model alongside old one and run inference on both but only server the prediction from old model until new one is validated
- bandits are an interesting class of algorithms, used to maximize payout while exploring which models (slot machines) to use to get the best result
- bandit feedback = partial feedback, results for some but not necessarily for others
	- just like the gating problem at teiko!
	- contextual bandit algorithms balance showing users things they will like known from data acquired with things they might like to fill data holes, as opposed to bandits for model evaluation
	- exploration-exploitation tradeoff

ch8: data distribution shifts + monitoring
- degenerate feedback loops are a little curious basically model's decisions influence user behavior, which makes those decisions more prevalent artificially. 
	- ie. ranking certain movies, highly, users click them more because they are higher, model thinks these are super popular, ranks even higher. in reality, maybe the same as something just under it, but was clicked more so now it's moving up. obscure. can then use position as a feature 
- data distribution shifts are sometimes not even data distribution shifts. they could just be things like data pipeline bugs or missing values treated incorrectly. necessitates monitoring across the pipeline
- there are types of data distribution shifts, not always immediately relevant though bc kinda hard to determine this is the cause first, and then attributing types is not super practical. but human errors are also paramount and so real data shift should never be assumed
- helps the most to monitor distributions, most importantly the inputs
- two sample tests are sometimes useful to detect differing source distributions, and lower dimensionality also helps. simplicity i suppose would be an apt summary
- observability = setting up the system in such a way to see inside, monitoring = tracking, measuring, logging, etc. different things
	- observability makes the assumption that the internal state of a system can be inferred from knowledge of its external outputs. intuitively this seems like perhaps a more important idea but it is not emphasized as such nor is it clicking immediately as to why  

ch7: model deployment and prediction service
- batch prediction only with batch features = stale features, computed prior in groups 
- online prediction with batch features = stale features but computed on demand
	- useful if input space is massive and relatively sparse compared to realized inputs
- online prediction = uses batch and/or streaming features = features computed from incoming data
- batch prediction is cool, but is usually for when online is too expensive or slow or use case is not critical enough
- unifying batch processing and stream processing is interesting. 
- some model compression methods = low rank approximation, pruning (making some nodes 0), quantization, knowledge distillation (make a student model)
- network latency often hurts you much more than computation latency. seeing this with editable gating haha
- edge devices and ML chips are curious. this is exactly etched lol
- intermediate representations live between framework code i.e. pytorch and hardware machine code. so hardware developers just need to support this instead of every individual framework
- hardware aware model optimization is deep. 498 adjacent stuff. i.e. nvidia figures out ways to make resnet-50 run really fast on ___ nvidia system. ML can be used to optimize the computation graphs of ML models haha

ch6: model dev + offline evaluation
- my intuition for common problems and suitable algs is not as good as it could be i.e. abnormality detection
- always always compare a method's assumptions to your data first. start simple. use a random seed and versioning obvi
- "ensemble methods such as boosting, together with resampling, have shown to help with imbalanced datasets" curious
	- bagging = sample w/replacement to make N sub-datasets, and train N sub-classifiers that aggregate into one classifier
	- boosting = weight misclassified samples higher in the next classifier, average results
	- stacking = train base learners and then a meta-learner to learn from what they learned and how they fit together
		- comp bio proj used this to fuse GAT + plmNN, very good intuition because its not obvious how structure + sequence fit together maybe
- overfitting a single batch of data is an interesting check to see if model is doing what its supposed to. 
- gradient checkpointing: only store activations at certain points, during backward pass just rerun forward pass from closest checkpoint to get gradients. covered in 498 but didn't rly click. 
	- used for combatting instability from too small of batch sizes
- Parallelism (also covered in 498!) 
	- **data parallelism:** give each device the whole model, split the data up, train separately, and accumulate gradients. sync means stragglers, but async means staleness. main worker has a higher load as well. **benefit is training speed**, because more data is consumed simultaneously. assumes model can fit on GPU though
	- **model parallelism:** **model is too large for one machine**, so put different parts of the model on different machines. **helps memory** but not necessarily parallel computation right away. splitting horizontally (layers stay intact) needs pipeline parallelism, and vertically needs tensor parallelism. both need high eng effort comparatively
		- **pipeline parallelism:** model layers are split onto different machines. this splits computations into pieces so that more pieces of the model (more machines) can work simultaneously. more saturation, less bubbles. **scales throughput**
		- **tensor parallelism:** model layers themselves are split, i.e. weight and bias matrices. **helps latency** and so effects a quicker response time. does not scale with machines bc limited by intra-node communication bandwidth 
	- in practice you usually use a big mix
	- ZeRO optimizer paper from 498 speeds up DP by splitting optimizer state and optionally more of the model, so modelP on top of dataP, saves memory without too much more communication.
		- i remember writing this paper summary but didn't internalize importance. it's so intuitive though it's beautiful
		- need to drill in reduce-scatter and all-gather definitions
		- this is pytorch's fully sharded data parallel feature. wow extremely cool
- wtfff learned optimizer?? learn how much to update the weights?? sounds so sus but architectural search overall seems so cool. i wonder where this has come since writing of the book
	- supernet once-for-all lmao 😭 
	- autoML has transitioned after time of writing to using proxies to predict instead of spamming GPUs trying a bunch of stuff
	- LMAO counting number of FLOPs in a network has stronger correlation than the fancy proxies that's so funny
- autoML in industry is moreso for quick baselines and hyperparameter tuning, not experimental architectures. data > arch in industry, meaning fixing your data usually moves the business needle more than convoluted arch changes 
	- makes sense, there are so many other pieces of the process than just alg in industry that it doesn't make sense to put such a disproportionate amount of effort into using something like this
-  “all models are wrong, but some are useful.” haha
- always compare metrics to a baseline
- calibration important! how exactly to calibrate neural nets?
- evaluation by slices = which subsets of data is performance most critical on. aggregation hides slice level metrics

ch5: feature engineering. lol fade wtf is an interpretable model anyway 
- = choosing what information to use and how to extract it into a manner that is usable by the model
- missing not at random vs. missing at random vs. missing completely at random
	- not all missing values are the same
- feature scaling is very important and relatively simple but often overlooked
- "ML models tend to struggle with features that follow a skewed distribution" - good to know. also "neural networks don't work well with inputs that aren't unit variance"
- it is difficult to encode categorical features if production might see new categories that did not exist in training. i.e. brands on amazon. but there are tricks
- positional embeddings relevant if things have an order but alg does not respect it inherently i.e. transformer. "Fourier features have been shown to improve models’ performance for tasks that take in coordinates (or positions) as inputs." very curious
- data leakage = "a form of the label leaks into the set of features used for making predictions, and this info is not available during inference"
	- unfortunately all the default examples are medical lol
	- figure out if any information is going into the model that will not be available at inference time. much of it relies on understanding how the data was generated i.e. two images of a patient 5 seconds apart need to stay in the same split obviously
- new features should be evaluated by importance to the model and generalization (will it be available in production). interpretability packages are useful as well
- intuition. clear thinking and iteration

ch4: training data
- sampling (simple random vs. nonprobability = anything not random and instead based on some criteria ie. stratified, convenience, expert, reservoir sampling is very cool)
	- reservoir samplling is for streaming data: ensure equal probability of choosing the new item without knowing how many items you will see. keep a reservoir of the first k elements, and then generate a random number x from 1 thru n with a running total n. if 1 <= x <= k, replace item x. provably every element has a k/n chance of being in the reservoir
	- importance sampling lets you sample from an unknown/expensive distribution via a known/cheap distribution using the relation b/w the two. ie reward policy output from a new action without going all the way to end of time horizon after new action OR ie. correcting for sample bias using relative populations if you surveyed all younger but know how younger relate to older
- labeling (hand labeling = SLOW and not private, natural labels are convenient and are good to start from)
- data lineage is important, ie. to distinguish quality old data vs less good new data, or see biases
- turning software features ie. reactions into feedback is cool and implicit labels ie. not reacting to a rec and user actions in general as feedback on ML. very easy now to see how facebook can optimize for reactivity lmao so straightforward
- window length refers to how quickly you get user feedback to make a label. ie very quick for a youtube rec or longer for fraud detection. but you probably want some labels quickly to iterate model 
- weak supervision, semi-supervision, transfer learning, and active learning combat the lack of labels issue
	- weak supervision = use labeling functions that encode heuristics, debug these until they are somewhat alright. programmatic labeling. requires domain expertise for sure, but viable with a small and disjoint label space I guess
	- semi supervision = train on a small set of labeled data, use this model to label more data, and continue. self-training, sounds super sus and risky for overfitting
	- transfer learning = use a previously trained model for something else, usually a something else with little labeled data. can fine tune as well
	- active learning = label specific samples that is most impactful for the model according to some evaluation ie. label whatever your model is least certain about. very cool with real-time data to tackle distribution shift. needs ground truths though
- class imbalance is buns, need to ensure good performance on the more important/costly classes even if it hurts overall performance
	- can be affected at the metric level, data level (change the distribution), or alg level. class-balanced and focal loss return! everything follows from intuition
- data augmentation is relevant in non imaging based models as well
	- very interesting that changing just 1 pixel misclassifies 16% of imagenet test

ch3: data engineering fundamentals
- many data types (user input, user behavior, system logs, internal data like inventory or sales, third party data ie. web habits for a certain demographic group) that can be used
- many formats (CSV, Parquet for column-major to read features easily and binary (smaller and faster to unload bc utilizes cache well without jumping around memory))
- ludwig and h2o autoML are declarative ml systems, declare the inputs and the task and it comes up with a model to use... cool but seems kinda counter, removes all role of a domain expert's intuition and judgement, also does not help with anything else like monitoring or maintenance
- data warehouse = storing structured data, data lake = storing unstructured data
- ACID = atomicity, consistency, isolation, durability
- data can be moved through service (REST, RPC) or real-time transport (message queue or pubsub model)
- stream features = get from rapidly changing data, batch features = computed less frequently in bulk. systems often have both

ch2: intro to ml sys design
- hierarchical classification is useful for high cardinality problems (large number of classes)
- multilabel stuff, there is a section in [[ml fundamentals]] on this
- multi-objective ML can benefit from 1 model per loss and combine model results instead of combining loss first and then 1 model
	- ie. if you want to filter NSFW and bad quality posts, 1 model per each and combine results with coefficients instead of combine loss
	- maintain modularity essentially
- ML is only useful if it moves the needle on some business metric. everything is ultimately business, needs careful translation
- highly iterative process
- question of data vs mind (algorithms). i feel like data wins has to contain patterns to be picked up on and represent enough of everything that has to be learned yk

ch1: overview of ML
- academia vs industry vary largely in different stakeholder requirements, computational priority, capital, data properties, and interpretability requirements
- studying algs is such a small piece of the puzzle relative to the big picture, which includes deployment, observability/monitoring, maintenance, infra, data stack, etc