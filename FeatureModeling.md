# Feature Modeling

jUCMNav supports combined feature and goal modeling as well as analysis
by defining feature models as a special case of goal models. Feature and
goal models are analyzed together at the same time using the *Feature
Model Strategy Algorithm*. First, select the "Feature Model Strategy
Algorithm" in the jUCMNav preferences (top menu: Window - Preferences -
jUCMNav - GRL Strategy Evaluation Algorithm - GRL Evaluation Algorithm
Select = Feature Model Strategy Algorithm; GRL Evaluation Algorithm
Tolerance = 0; check Automatically select mandatory features). Right
click the background of the editor and select "Add Feature Model
diagram" to create a feature model diagram. Then, add models elements to
the feature model with the help of the new palette:

\<OBJECT CLASSID="clsid:D27CDB6E-AE6D-11cf-96B8-444553540000"
WIDTH="895" HEIGHT="626"
CODEBASE="<http://active.macromedia.com/flash5/cabs/swflash.cab#version=7,0,0,0>"\>
\<PARAM NAME=movie VALUE="%ATTACHURL%/feature\_model\_edit.swf"\>
\<PARAM NAME=play VALUE=true\> \<PARAM NAME=loop VALUE=false\> \<PARAM
NAME=wmode VALUE=transparent\> \<PARAM NAME=quality VALUE=low\> \<EMBED
SRC="%ATTACHURL%/feature\_model\_edit.swf" WIDTH=895 HEIGHT=626
quality=low loop=false wmode=transparent
TYPE="application/x-shockwave-flash"
PLUGINSPAGE="<http://www.macromedia.com/shockwave/download/index.cgi?P1_Prod_Version=ShockwaveFlash>"\>
\</EMBED\> \</OBJECT\>

The contribution values of mandatory or optional links are not set by
the modeler. The *Feature Model Strategy Algorithm* will set these
values automatically to preserve the semantics of mandatory and optional
links.

Features can be used directly in goal models to capture the impact of
features on high-level goals and system qualities:

\<OBJECT CLASSID="clsid:D27CDB6E-AE6D-11cf-96B8-444553540000"
WIDTH="895" HEIGHT="626"
CODEBASE="<http://active.macromedia.com/flash5/cabs/swflash.cab#version=7,0,0,0>"\>
\<PARAM NAME=movie VALUE="%ATTACHURL%/goal\_model\_impact.swf"\> \<PARAM
NAME=play VALUE=true\> \<PARAM NAME=loop VALUE=false\> \<PARAM
NAME=wmode VALUE=transparent\> \<PARAM NAME=quality VALUE=low\> \<EMBED
SRC="%ATTACHURL%/goal\_model\_impact.swf" WIDTH=895 HEIGHT=626
quality=low loop=false wmode=transparent
TYPE="application/x-shockwave-flash"
PLUGINSPAGE="<http://www.macromedia.com/shockwave/download/index.cgi?P1_Prod_Version=ShockwaveFlash>"\>
\</EMBED\> \</OBJECT\>

Scenario models describe features in more detail (e.g., the Password
feature is added to this scenario model):

\<OBJECT CLASSID="clsid:D27CDB6E-AE6D-11cf-96B8-444553540000"
WIDTH="988" HEIGHT="626"
CODEBASE="<http://active.macromedia.com/flash5/cabs/swflash.cab#version=7,0,0,0>"\>
\<PARAM NAME=movie
VALUE="%ATTACHURL%/describe\_feature\_with\_scenario.swf"\> \<PARAM
NAME=play VALUE=true\> \<PARAM NAME=loop VALUE=false\> \<PARAM
NAME=wmode VALUE=transparent\> \<PARAM NAME=quality VALUE=low\> \<EMBED
SRC="%ATTACHURL%/describe\_feature\_with\_scenario.swf" WIDTH=988
HEIGHT=626 quality=low loop=false wmode=transparent
TYPE="application/x-shockwave-flash"
PLUGINSPAGE="<http://www.macromedia.com/shockwave/download/index.cgi?P1_Prod_Version=ShockwaveFlash>"\>
\</EMBED\> \</OBJECT\>

The variable "\_GRL\_Password" enables feature configurations to be
synchronized with scenario models. In this case, if the feature Password
is selected (i.e., its evaluation value equals 100), then the branch
with the Password stub is chosen when traversing the scenario model.
Feature configurations are defined with the help of GRL strategies.
Switch to the jUCMNav Execution perspective to define and evaluate
strategies. When a strategy is evaluated, the strategy algorithm
verifies whether the configuration is valid:

\<OBJECT CLASSID="clsid:D27CDB6E-AE6D-11cf-96B8-444553540000"
WIDTH="988" HEIGHT="626"
CODEBASE="<http://active.macromedia.com/flash5/cabs/swflash.cab#version=7,0,0,0>"\>
\<PARAM NAME=movie
VALUE="%ATTACHURL%/evaluate\_goals\_and\_features.swf"\> \<PARAM
NAME=play VALUE=true\> \<PARAM NAME=loop VALUE=false\> \<PARAM
NAME=wmode VALUE=transparent\> \<PARAM NAME=quality VALUE=low\> \<EMBED
SRC="%ATTACHURL%/evaluate\_goals\_and\_features.swf" WIDTH=988
HEIGHT=626 quality=low loop=false wmode=transparent
TYPE="application/x-shockwave-flash"
PLUGINSPAGE="<http://www.macromedia.com/shockwave/download/index.cgi?P1_Prod_Version=ShockwaveFlash>"\>
\</EMBED\> \</OBJECT\>

Several strategies can be compared against each other in terms of
whether the feature configuration is valid and in terms of the impact of
the configuration on goal model elements:

\<OBJECT CLASSID="clsid:D27CDB6E-AE6D-11cf-96B8-444553540000"
WIDTH="988" HEIGHT="626"
CODEBASE="<http://active.macromedia.com/flash5/cabs/swflash.cab#version=7,0,0,0>"\>
\<PARAM NAME=movie VALUE="%ATTACHURL%/compare\_strategies.swf"\> \<PARAM
NAME=play VALUE=true\> \<PARAM NAME=loop VALUE=false\> \<PARAM
NAME=wmode VALUE=transparent\> \<PARAM NAME=quality VALUE=low\> \<EMBED
SRC="%ATTACHURL%/compare\_strategies.swf" WIDTH=988 HEIGHT=626
quality=low loop=false wmode=transparent
TYPE="application/x-shockwave-flash"
PLUGINSPAGE="<http://www.macromedia.com/shockwave/download/index.cgi?P1_Prod_Version=ShockwaveFlash>"\>
\</EMBED\> \</OBJECT\>

With the help of the variables mentioned earlier, the feature
configuration also influences the traversal of the scenario model:

\<OBJECT CLASSID="clsid:D27CDB6E-AE6D-11cf-96B8-444553540000"
WIDTH="988" HEIGHT="626"
CODEBASE="<http://active.macromedia.com/flash5/cabs/swflash.cab#version=7,0,0,0>"\>
\<PARAM NAME=movie VALUE="%ATTACHURL%/impact\_on\_scenarios.swf"\>
\<PARAM NAME=play VALUE=true\> \<PARAM NAME=loop VALUE=false\> \<PARAM
NAME=wmode VALUE=transparent\> \<PARAM NAME=quality VALUE=low\> \<EMBED
SRC="%ATTACHURL%/impact\_on\_scenarios.swf" WIDTH=988 HEIGHT=626
quality=low loop=false wmode=transparent
TYPE="application/x-shockwave-flash"
PLUGINSPAGE="<http://www.macromedia.com/shockwave/download/index.cgi?P1_Prod_Version=ShockwaveFlash>"\>
\</EMBED\> \</OBJECT\>

The *Feature Model Strategy Algorithm* can be set to automatically
select mandatory features:

\<OBJECT CLASSID="clsid:D27CDB6E-AE6D-11cf-96B8-444553540000"
WIDTH="988" HEIGHT="626"
CODEBASE="<http://active.macromedia.com/flash5/cabs/swflash.cab#version=7,0,0,0>"\>
\<PARAM NAME=movie VALUE="%ATTACHURL%/auto\_select\_mandatory.swf"\>
\<PARAM NAME=play VALUE=true\> \<PARAM NAME=loop VALUE=false\> \<PARAM
NAME=wmode VALUE=transparent\> \<PARAM NAME=quality VALUE=low\> \<EMBED
SRC="%ATTACHURL%/auto\_select\_mandatory.swf" WIDTH=988 HEIGHT=626
quality=low loop=false wmode=transparent
TYPE="application/x-shockwave-flash"
PLUGINSPAGE="<http://www.macromedia.com/shockwave/download/index.cgi?P1_Prod_Version=ShockwaveFlash>"\>
\</EMBED\> \</OBJECT\>
