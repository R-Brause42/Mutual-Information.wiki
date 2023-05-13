<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 3.2//EN">
<HTML>

<HEAD>
	<META HTTP-EQUIV="Content-Type" CONTENT="text/html;CHARSET=iso-8859-1">
</HEAD>

<BODY BGCOLOR="#FFFFCC">

<H2 ALIGN="CENTER"><IMG SRC="images/AGASA.gif" WIDTH="744" HEIGHT="71" ALIGN="BOTTOM" BORDER="0"><B><FONT FACE="Arial, Helvetica"><BR>
<BR>
The Mutual Information Analysis Tool</FONT></B></H2>
<P><FONT FACE="Arial, Helvetica">The tool computes the mutual Information (MI) between several input variables</FONT><I><FONT
FACE="Arial, Helvetica"> x</FONT></I><SUB><I><FONT FACE="Arial, Helvetica">i</FONT></I></SUB><FONT FACE="Arial, Helvetica">
(features) and an output variable </FONT><I><FONT FACE="Arial, Helvetica">y</FONT></I><FONT FACE="Arial, Helvetica">
time series.</FONT></P>
<P ALIGN="CENTER"><IMG SRC="https://uni.r-brause.de/software/MI2/images/modell.jpg" WIDTH="481" HEIGHT="143" ALIGN="BOTTOM" BORDER="0" HSPACE="5" VSPACE="5"></P>
<P><FONT FACE="Arial, Helvetica">For linear relations (e.g. by a linear mixing matrix) the mutual information serves
as a mean to unmix the independent sources, see <A HREF="http://en.wikipedia.org/wiki/Blind_signal_separation">blind source separation</A>. Here, we have another
question: Before analyzing the relations, what are the most important, essential features for predicting the output?
For linear and <B>non-linear</B> functions
y (x<SUB>1</SUB>,x<SUB>2</SUB>,..) the mutual information MI (y,x<SUB>1</SUB>,x<SUB>2</SUB>,..)
is maximal for the essential inputs. In order to find them, the generalized mutual information (GMI) is computed
(see the <A HREF="literature.html">literature</A>)
between the target y(t) and</FONT></P>

<UL>
	<LI><FONT FACE="Arial, Helvetica">each variable with different time delays or</FONT>
	<LI><FONT FACE="Arial, Helvetica">each input x in precondition on already selected, better features with GMI (
	y(x) | x</FONT><SUB><FONT FACE="Arial, Helvetica">1</FONT></SUB><FONT FACE="Arial, Helvetica">*, x</FONT><SUB><FONT
	FACE="Arial, Helvetica">2</FONT></SUB><FONT FACE="Arial, Helvetica">*..) = max</FONT>
</UL>

<P><FONT FACE="Arial, Helvetica">Thus, the input features are ranked due to their importance.<BR>
The GMI tool is implemented as a </FONT><A HREF="http://java.sun.com/products/javawebstart/overview.html"><FONT
FACE="Arial, Helvetica">Java Web Start</FONT></A><FONT FACE="Arial, Helvetica"> application. This means, that</FONT></P>

<UL>
	<LI><FONT FACE="Arial, Helvetica">by clicking on the indicated link, you download always the most actual version
	of the program</FONT>
	<LI><FONT FACE="Arial, Helvetica">if you download it once, your local copy can be executed always even without
	an internet connection</FONT>
	<LI><FONT FACE="Arial, Helvetica">the reading and writing on your computer is only possible with your explicite
	permission</FONT>
</UL>

<P><FONT FACE="Arial, Helvetica">The tool can be downloaded in the </FONT><A HREF="downloads.html"><FONT FACE="Arial, Helvetica">download
section</FONT></A><FONT FACE="Arial, Helvetica">.</FONT></P>

<P><FONT FACE="Arial, Helvetica">If you need any help, please refer to the </FONT><A HREF="help.html"><FONT FACE="Arial, Helvetica">help
section</FONT></A><FONT FACE="Arial, Helvetica">.<BR>
<BR>
If there are any problems, please contact </FONT><A HREF="../../kontakt_en.html"><FONT
FACE="Arial, Helvetica">R.Brause</FONT></A><FONT FACE="Arial, Helvetica">.</FONT>

</BODY>

</HTML>