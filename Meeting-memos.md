## 04/12/2018
- our next meeting will be on the 19th of April
- Kinga & Isti will add new features to the "commonsense-rc" system ([paper](https://arxiv.org/pdf/1803.00191.pdf), [code](https://github.com/intfloat/commonsense-rc)). In particular they will
  - experiment with 4lang graphs as a substitute for / addition to ConceptNet graphs
  - create an interface to add arbitrary features similar to that of Peter's [ML framework](https://github.com/recski/semantic_parsing_szte_bme/tree/master/machine_comprehension_baselines/Peter)

- Ádám's 4lang service is up and running, under hlt.bme.hu/4lang, starter code is available in his [notebook](https://github.com/recski/semantic_parsing_szte_bme/blob/master/nli_baselines/Adam/4lang_demo.ipynb). The URL also hosts an interactive online demo of text_to_4lang and dict_to_4lang functionality

## 03/29/2018
- our next meeting will be in two weeks, on the 12th of April
- we created a Slack team for the project, because mailing lists are so 20th century :)
- Péter presented a strong baseline for the machine comprehension task that achieves around 69% accuracy
- Kinga & Isti are working towards understanding the [paper](https://arxiv.org/pdf/1803.00191.pdf) and [pytorch code](https://github.com/intfloat/commonsense-rc) of the team currently in second place

- Ádám introduced his HTTP service on top of the 4lang library, which is now accessible to all under hlt.bme.hu/4lang, see the [notebook](https://github.com/recski/semantic_parsing_szte_bme/blob/master/nli_baselines/Adam/4lang_demo.ipynb) for details.
The above URL will also host an online interactive demo very soon.

- We should also check out
   - the [Race dataset](http://www.cs.cmu.edu/~glai1/data/race/)
   - the [UCCA paser](http://www.cs.huji.ac.il/~danielh/ucca/)



## 03/08/2018
- our next meeting will be in two weeks, on the 22nd of March

- Péter's [evaluator](https://github.com/recski/semantic_parsing_szte_bme/tree/master/nli_baseline/Evaluator) shall be the basis of a shared evaluation tool. Please contribute according to your needs and send pull requests

- Vanda's [baseline](https://github.com/recski/semantic_parsing_szte_bme/tree/master/nli_baselines/Vanda) shall be the basis of shared code for using traditional ML methods (e.g. logistic regression)

- Kinga and Gábor R. will build a module for simple NN experiments using pytorch, with help from Gábor B. in specifying common representations.

- Our tentative agenda for next time:

	- we'll discuss two papers from the [[Reading list]]: 
		- Gong et al 2017 will be presented by Gábor B. and/or Vanda
		- Conneau et al 2017 will be presented by Gábor R. and/or tbd

	- Ádám will present his 4lang-related developments, focussing on a tool that allows all of us to use various 4lang 		representations in our experiments
## 03/01/2018
- we ended up using Google Hangouts for the meeting, since that works well on all platforms and also allows for more than 2 participants. We'll try to do the same next week: I scheduled a Hangouts call and added Vera, Ricsi, and Gábor; please let me know if anyone else is planning to join the call from "outside".

- baseline systems for the NLI task were briefly introduced by their respective developers: Vanda, Kinga, Péter, and Ádám. They will all upload and briefly document their code (and results, if any!) to our shared repository (https://github.com/recski/semantic_parsing_szte_bme) within the next few days. We'll all have a look before Thursday to get an overview of what they've been up to.

- we'll compile a list of papers on the wiki page of the above repository and each week we'll ask someone to present one of them.

## 01/18/2018
- we agreed to continue the conversation in English so that non-Hungarian students might join the project easier later on

- in the beginning we shall focus on the multNLI task on kaggle:
https://www.kaggle.com/c/multinli-matched-open-evaluation

- in the next two weeks each of us will try to think of a simple baseline, implement it and test it on the above dataset, to get our first insights about the task and the data.

- we'll have regular meetings via skype once a week, the time of which we'll vote on when spring term timetables finalized. I have set up a doodle with time slots from Monday through Friday, please
indicate your preferences when you can:
https://doodle.com/poll/sezksbc6vnfr3293

- we'll share all code and documentation in a single GitHub repository, which I've set up under https://github.com/recski/semantic_parsing_szte_bme
Please send me your GitHub usernames so I can add them as collaborators.

- we'll start compiling a list of papers to read on the wiki page of the GitHub repository
