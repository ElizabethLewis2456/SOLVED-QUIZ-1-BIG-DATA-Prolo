Download Link: https://assignmentchef.com/product/SOLVED-QUIZ-1-BIG-DATA-Prolo

<p></p>
<p>
	<b><span>QUIZ</span></b><b><span>&nbsp;</span></b><b><span>1:</span></b><b><span>&nbsp;&nbsp;</span></b><b><span>BIG</span></b><b><span>&nbsp;</span></b><b><span>DATA</span></b>
</p>

	<p>
		Please generate a single PDF ﬁle&nbsp;using&nbsp;R&nbsp;Markdown.
	</p>
	<p>
		You&nbsp;may&nbsp;either&nbsp;knit&nbsp;directly&nbsp;to&nbsp;PDF&nbsp;or&nbsp;create&nbsp;an&nbsp;HTML&nbsp;document&nbsp;and&nbsp;convert&nbsp;it&nbsp;to&nbsp;PDF.
	</p>
	<p>
		Once&nbsp;completed,&nbsp;submit&nbsp;the&nbsp;PDF&nbsp;via&nbsp;Turnitin&nbsp;on&nbsp;the&nbsp;course&nbsp;webpage.
	</p>
	<p align="justify">
		<b>Caution:</b><b>&nbsp;&nbsp;</b>Do&nbsp;not&nbsp;set&nbsp;a&nbsp;seed. &nbsp;If&nbsp;you&nbsp;do,&nbsp;no&nbsp;credit&nbsp;will&nbsp;be&nbsp;given&nbsp;for&nbsp;this&nbsp;quiz. &nbsp;The&nbsp;same&nbsp;penalty&nbsp;applies&nbsp;if&nbsp;you&nbsp;do&nbsp;not&nbsp;use&nbsp;R&nbsp;Markdown&nbsp;to&nbsp;generate&nbsp;a&nbsp;single&nbsp;document.&nbsp;When&nbsp;a&nbsp;word&nbsp;limit&nbsp;is&nbsp;speciﬁed&nbsp;(e.g.,&nbsp;50&nbsp;words),&nbsp;do&nbsp;not&nbsp;exceed&nbsp;it;&nbsp;otherwise,&nbsp;no&nbsp;credit&nbsp;will&nbsp;be&nbsp;given.&nbsp;You&nbsp;may&nbsp;count&nbsp;words&nbsp;at&nbsp;https://wordcounter.net/.
	</p>
	<p>
		<b>Total</b><b>&nbsp;</b><b>10</b><b>&nbsp;</b><b>marks</b><b>&nbsp;</b><b>(each</b><b>&nbsp;</b><b>1</b><b>&nbsp;</b><b>mark).</b>
	</p>
	<p>
		1. &nbsp;Import&nbsp;the&nbsp;dataset&nbsp;&nbsp;Carseats&nbsp;from&nbsp;R-package&nbsp;&nbsp;ISLR2.&nbsp;&nbsp;&nbsp;You&nbsp;can&nbsp;view&nbsp;information&nbsp;about&nbsp;the&nbsp;data&nbsp;by&nbsp;typing
	</p>
	<p>
		&gt; &nbsp;??ISLR2::Carseats
	</p>
	<p>
		This will display a one-line description of&nbsp;the dataset, along with the sample size and number of&nbsp;variables.&nbsp;&nbsp;Reprint&nbsp;the&nbsp;one-line&nbsp;description&nbsp;in&nbsp;your&nbsp;answer&nbsp;<b>(1</b><b>&nbsp;</b><b>mark)</b>.
	</p>
	<p>
		2.&nbsp;&nbsp;In&nbsp;the&nbsp;command&nbsp;window,&nbsp;type
	</p>
	<p>
		&gt;&nbsp;&nbsp;data("Carseats")
	</p>
	<p align="justify">
		Explain&nbsp;&nbsp;in &nbsp;<u>20</u><u>&nbsp;</u><u>words</u>&nbsp;&nbsp;what&nbsp;&nbsp;you &nbsp;see &nbsp;in&nbsp;&nbsp;the &nbsp;<b>En</b><b>vironment</b><b>&nbsp;</b>tab &nbsp;of&nbsp;RStudio. &nbsp;&nbsp;Speciﬁcally, &nbsp;how &nbsp;many&nbsp;observations and variables are in the&nbsp;Carseats dataset? &nbsp;Hint:&nbsp;You may&nbsp;need to&nbsp;click&nbsp;the&nbsp;dataset&nbsp;name&nbsp;to&nbsp;view&nbsp;details.
	</p>
	<p>
		3. &nbsp;Create&nbsp;a&nbsp;new&nbsp;binary variable,&nbsp;HighSales,&nbsp;to&nbsp;indicating whether&nbsp;Sales&nbsp;is&nbsp;above&nbsp;its&nbsp;median&nbsp;value. &nbsp;Try:
	</p>
	<p>
		&gt;&nbsp;&nbsp;HighSales &nbsp;&lt;- &nbsp;Carseats$Sales &nbsp;&gt;=&nbsp;median(Carseats$Sales)
	</p>
	<p>
		Explain&nbsp;in&nbsp;<u>20</u><u>&nbsp;</u><u>words</u>&nbsp;what&nbsp;changed&nbsp;in&nbsp;the&nbsp;<b>Environment </b>tab&nbsp;of RStudio.
	</p>
	<p>
		4. &nbsp;Remove&nbsp;HighSales,&nbsp;which&nbsp;you&nbsp;created&nbsp;in&nbsp;Q3,&nbsp;using&nbsp;rm(HighSales),&nbsp;and&nbsp;run&nbsp;the&nbsp;following&nbsp;code.
	</p>
	<p>
		&gt;&nbsp;&nbsp;Carseats$HighSales &nbsp;&lt;- &nbsp;Carseats$Sales &nbsp;&gt;=&nbsp;median(Carseats$Sales)
	</p>
	<p>
		Explain in <u>20</u><u>&nbsp;</u><u>words</u>&nbsp;what the code right above produces, referring to the <b>Environment </b>tab of&nbsp;RStudio.
	</p>
	<p>
		5.&nbsp;&nbsp;Additionally,&nbsp;each&nbsp;observation&nbsp;is&nbsp;assigned&nbsp;to&nbsp;the&nbsp;training&nbsp;set&nbsp;with&nbsp;75%&nbsp;probability&nbsp;and&nbsp;to&nbsp;the&nbsp;test&nbsp;set&nbsp;with&nbsp;25%&nbsp;probability.&nbsp;&nbsp;The&nbsp;following&nbsp;three&nbsp;lines&nbsp;of&nbsp;R&nbsp;code&nbsp;perform&nbsp;this&nbsp;sample&nbsp;split.
	</p>
	<p>
		&gt;&nbsp;&nbsp;train&nbsp;&nbsp;&lt;-&nbsp;&nbsp;runif(N)&nbsp;&nbsp;&lt;=&nbsp;&nbsp;0&nbsp;.75 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;# &nbsp;N&nbsp;&nbsp;is&nbsp;&nbsp;number&nbsp;&nbsp;of&nbsp;&nbsp;observations; &nbsp;you&nbsp;&nbsp;should&nbsp;&nbsp;find&nbsp;&nbsp;N&nbsp;.&nbsp;&gt;&nbsp;&nbsp;Carseats&nbsp;.train&nbsp;&nbsp;&lt;-&nbsp;&nbsp;Carseats[train,&nbsp;&nbsp;]&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#&nbsp;&nbsp;training&nbsp;&nbsp;sample
	</p>
	<p>
		&gt;&nbsp;&nbsp;Carseats&nbsp;.test&nbsp;&nbsp;&lt;-&nbsp;&nbsp;Carseats[!&nbsp;train,&nbsp;&nbsp;]&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#&nbsp;&nbsp;test&nbsp;&nbsp;sample
	</p>
	<p>
		Use&nbsp;the&nbsp;R&nbsp;function&nbsp;length() to&nbsp;print&nbsp;the&nbsp;numbers&nbsp;of observations&nbsp;in&nbsp;the&nbsp;training&nbsp;and&nbsp;test&nbsp;samples.
	</p>
	<p>
		6. &nbsp;Let X1 &nbsp;:= Price.&nbsp;Select two additional predictors, denoted (X2&nbsp;;&nbsp;X3&nbsp;) (do not select Sales or HighSales).&nbsp;Using&nbsp;the&nbsp;training&nbsp;sample&nbsp;from&nbsp;Q5,&nbsp;regress&nbsp;Sales&nbsp;on&nbsp;each&nbsp;Xj ,&nbsp;j&nbsp;=&nbsp;1;&nbsp;2;&nbsp;3,&nbsp;separately. &nbsp;Display&nbsp;the&nbsp;re-&nbsp;sults&nbsp;in&nbsp;a&nbsp;ﬁgure&nbsp;with&nbsp;three&nbsp;horizontally&nbsp;arranged&nbsp;plots,&nbsp;similar&nbsp;to&nbsp;the&nbsp;example&nbsp;below.&nbsp;Ensure&nbsp;that&nbsp;the&nbsp;axes&nbsp;are&nbsp;labeled&nbsp;with&nbsp;appropriate&nbsp;variable&nbsp;names&nbsp;rather&nbsp;than&nbsp;R symbols&nbsp;or&nbsp;generic&nbsp;labels&nbsp;like&nbsp;Xj .
	</p>

<p>
	
</p>
<p>
	7. &nbsp;Using the training sample from&nbsp;Q5,&nbsp;regress&nbsp;Sales on&nbsp;(X1&nbsp;,&nbsp;X2&nbsp;,&nbsp;X3&nbsp;),&nbsp;the&nbsp;three&nbsp;predictors&nbsp;selected&nbsp;in&nbsp;Q6.&nbsp;Predict&nbsp;Sales&nbsp;at&nbsp;the&nbsp;median&nbsp;values&nbsp;of&nbsp;(X1&nbsp;,&nbsp;X2&nbsp;,&nbsp;X3&nbsp;)&nbsp;and&nbsp;compute&nbsp;a&nbsp;95%&nbsp;conﬁdence&nbsp;interval.&nbsp;&nbsp;Then,&nbsp;repeat&nbsp;the&nbsp;prediction&nbsp;to&nbsp;compute&nbsp;a&nbsp;95%&nbsp;prediction&nbsp;interval.
</p>
<p>
	Hint:&nbsp;median(A)&nbsp;computes&nbsp;the&nbsp;median&nbsp;of variable&nbsp;A.
</p>
<p>
	8. &nbsp;Using&nbsp;the&nbsp;predictions&nbsp;from&nbsp;Q7,&nbsp;compute&nbsp;the&nbsp;mean&nbsp;squared&nbsp;error&nbsp;(MSE)&nbsp;for&nbsp;the&nbsp;test&nbsp;sample&nbsp;created&nbsp;in&nbsp;Q5.&nbsp;&nbsp;The&nbsp;test&nbsp;MSE&nbsp;is&nbsp;given&nbsp;as
</p>
<p>
	
</p>
<p>
	where&nbsp;Ntest &nbsp;and&nbsp; are,&nbsp;respectively,&nbsp;the&nbsp;sample&nbsp;size&nbsp;of the&nbsp;test&nbsp;sample&nbsp;and&nbsp;the&nbsp;predicted&nbsp;value&nbsp;of&nbsp;Sales for&nbsp;observation&nbsp;i&nbsp;in&nbsp;the&nbsp;test&nbsp;sample.
</p>
<p>
	Hint:&nbsp;&nbsp;The&nbsp;mean&nbsp;squared&nbsp;error&nbsp;(MSE)&nbsp;on&nbsp;the&nbsp;training&nbsp;sample&nbsp;is
</p>
<p>
	
</p>
<p>
	where&nbsp;Ntrain &nbsp;is&nbsp;the&nbsp;sample&nbsp;size&nbsp;of the&nbsp;training&nbsp;sample&nbsp;and&nbsp; is&nbsp;the&nbsp;predicted&nbsp;value&nbsp;of &nbsp;Sales&nbsp;for&nbsp;observation&nbsp;i in&nbsp;the&nbsp;training&nbsp;sample. &nbsp;There&nbsp;are&nbsp;several&nbsp;ways&nbsp;of computing&nbsp;MSEtrain &nbsp;in&nbsp;R,&nbsp;including
</p>
<p>
	&gt;&nbsp;mean(summary(fit)$residuals<span>Λ</span>&nbsp;2)
</p>
<p>
	&gt;&nbsp;mean((Carseats.train$Sales&nbsp;&nbsp;-&nbsp;&nbsp;predict(fit,Carseats.train))<span>Λ</span>&nbsp;2)
</p>
<p align="right">
	9. &nbsp;Compute&nbsp;the&nbsp;training&nbsp;error&nbsp;rate&nbsp;of&nbsp;a&nbsp;logistic&nbsp;regression&nbsp;for&nbsp;the&nbsp;qualitative&nbsp;variable&nbsp;HighSales. &nbsp;Using&nbsp;the&nbsp;training&nbsp;set&nbsp;from&nbsp;Q5,&nbsp;ﬁt&nbsp;a&nbsp;logistic&nbsp;model&nbsp;to&nbsp;predict&nbsp;HighSales&nbsp;using&nbsp;the&nbsp;predictors&nbsp;(X1&nbsp;,&nbsp;X2&nbsp;,&nbsp;X3&nbsp;) selected&nbsp;above.&nbsp;&nbsp;Let&nbsp; =&nbsp;1&nbsp;if
</p>
<p align="right">
	Pr(HighSales&nbsp;=&nbsp;1j(X1&nbsp;,&nbsp;X2&nbsp;,&nbsp;X3&nbsp;) =&nbsp;(xi1,&nbsp;xi2,&nbsp;xi3))&nbsp;≥&nbsp;1/2
</p>
<p>
	and&nbsp; = 0,&nbsp;otherwise,&nbsp;for&nbsp;all&nbsp;training&nbsp;observations.
</p>
<p>
	Then,&nbsp;make&nbsp;a&nbsp;<u>confusion</u><u>&nbsp;</u><u>table</u><u>&nbsp;</u><u>and</u><u>&nbsp;</u><u>calculate</u><u>&nbsp;</u><u>the</u><u>&nbsp;</u><u>error</u><u>&nbsp;</u><u>rate</u>&nbsp;,&nbsp;i.e.,
</p>
<p>
	
</p>
<p>
	Hint:&nbsp;&nbsp;see&nbsp;the&nbsp;ﬁrst&nbsp;ﬁve&nbsp;pages&nbsp;of the&nbsp;tutorial&nbsp;material&nbsp;for&nbsp;classiﬁcation&nbsp;analysis.
</p>
<p>
	10. &nbsp;Compute&nbsp;the&nbsp;<b>test</b><b>&nbsp;</b><b>error</b><b>&nbsp;</b><b>rate</b><b>&nbsp;</b>for&nbsp;the&nbsp;logistic&nbsp;regression&nbsp;in&nbsp;Q9&nbsp;using&nbsp;the&nbsp;test&nbsp;sample&nbsp;in&nbsp;Q5.
</p>
<p>
	<br>
</p>

Contact Email: Contact@assignmentchef.com