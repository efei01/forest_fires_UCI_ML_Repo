# Presentation Script

Only say what the slide doesn't already show. Point at the slide for the rest.

---

## Person A: Question, Data, Preprocessing, Methods (slides 1–8)

**Slide 1 (Title)**
Hi, we're Eddie, Ben, and Charles.
**MAKE SURE: ONE PERSON SAYS EVERYBODY"S NAME> DON"T PAUSE AWKAREDLY AND WAIT FOR EACH PERSON TO SAY THEIR OWN NAME. THAT SHIT IS SO FUCKING DUMB ITSLIKE A MIDDLE SCHOOL SYMPTOM THAT NEVER WENT AWAY**
 Our project asks whether weather on the day that a forest fire started can tell us how much land that fire ends up burning.

**Slide 2 (Agenda)**
*heres the agenda*, the first person will just tell the audience which sections they are going to be responsible for, and then leads us onto the question section.

**Slide 3 (Question)**
The question has two halves. Can we predict burned area at all? And if we can, which features drive it? We picked linear models partly because their coefficients answer the second half directly.

**Slide 4 (Dataset)**
The FWI variables come from the Canadian Fire Weather Index system. They measure how dry the fuel is at different depths, from surface litter down to deep organic soil. For all of them, higher means drier and more fire-prone. Because this is secondary data, we're trusting how the original authors recorded each fire.

**Slide 5 (Response)**
This is the most important slide for understanding our results. Half the fires are zero, and two fires make up 28% of all the area burned. We kept hectares instead of taking a log because the big fires are the ones that matter. A model that does well only on small fires isn't useful. The trade-off is that a couple of fires will dominate everything that follows, and you'll see that come back.

**Slide 6 (EDA Results)**
Two takeaways. First, DMC and DC are strongly correlated, which is one reason we use ridge. Second, the months are badly unbalanced, so any coefficient for a rare month comes from one or two fires.

**Slide 7 (Preprocessing)**
Most of these choices are on the slide. The one to stress is that the scaling happens inside a pipeline. The scaler only ever sees the training portion of each fold, so nothing leaks in from the validation or test data.

**Slide 8 (Methods)**
Read it as a progression. The baseline sets the bar. OLS is the most interpretable. Ridge and LASSO each fix a weakness of OLS: ridge handles the collinearity, and LASSO does feature selection, which is literally our research question. KNN drops the linearity assumption completely.
*Handoff:* "[B] will walk through how we compared these fairly."

---

## Person B: Evaluation, Tuning, Results (slides 9–12)

**Slide 9 (Evaluation Protocol)**
Two things make this comparison fair. First, every model uses the exact same five folds. Second, the test set is touched exactly once, at the very end. We use RMSE because it's in hectares and it punishes badly missing a big fire.

**Slide 10 (Hyperparameter Tuning)**
Look at the shape of these curves. More regularization kept helping. LASSO's best setting threw out every feature, and KNN picked k = 33, averaging over about a tenth of each fold's training data. Every tuning process independently drifted towards "just predict the mean". That's our first real result.

**Slide 11 (Results 1/2)**
Every model, even the baseline, scores around 109 on test against about 40 in CV. That gap isn't the models; it's one fire. The test set got the single largest fire in the dataset, bigger than anything the models saw in training. Take that one fire out and test RMSE drops to about 26 for everyone.

**Slide 12 (Results 2/2)**
If we'd picked a winner by test score, we'd have picked OLS, the model with the most erratic coefficients and the worst CV score. That's exactly why selection has to happen on CV. Ridge has the best CV score, and its coefficients point the right way physically. But the gap between models is about a thousandth of the gap between folds. So honestly, nothing beats the baseline.
*Handoff:* "[C] will cover what that means for our question."

---

## Person C: Conclusions, Limitations, Next Steps (slides 13–16)

**Slide 13 (Answering the Question)**
So, our answer. The directions are right: hot, dry, windy means more burned. That gives us some confidence the signal is real. But it's tiny compared with the noise, and with these models, nothing predicts burned area better than the average.

**Slide 14 (Limitations)**
The core problem is in the first box. Half the fires are zero and a few are a thousand hectares, and weather on those days doesn't look that different. A least-squares model hedges towards the mean. The last box is the bigger point, though. Final fire size depends on things like response time and terrain, which simply aren't in the data.

**Slide 15 (Possible Improvements)**
Each of these targets a limitation we just covered. A log or Box-Cox transform stops two fires from dominating. The two-stage model separates "did it burn?" from "how much?". Trees can capture the hot-and-dry interaction that a linear model can't. More data fills the gaps nothing else can.

**Slide 16 (Thanks)**
To wrap up: the models didn't find a strong predictor, but our evaluation setup is what caught that. Without the baseline and the shared folds, we'd have reported a "winner" that's really just noise. Thanks, and we're happy to take questions.
