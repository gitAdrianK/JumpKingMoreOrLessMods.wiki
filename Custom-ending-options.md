Yes its AI generated slop, so there are probably explanations for nodes that are hallucinated, I just wanted to quickly get some kind of documentation going, and listing options and what have you is a menial task.

<html><body>
<!--StartFragment--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-reasoning"-->
<!--?end-->
<!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed"-->
<!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-0"-->
<html><head></head><body><p dir="ltr">Absolutely.<!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending-tail"--> With the parser and all supplied enum values, this can now be turned into a production-ready reference.</p>
<h1 dir="ltr">Ending XML Behaviour Tree Reference</h1>
<p dir="ltr">This document describes every behaviour-tree node supported by <code>EndingXmlParser</code>, including its XML syntax, required and optional elements, accepted values, and sprite/item/result enumerations.</p>
<h2 dir="ltr">XML conventions</h2>
<!--?end--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-1"--><ul><li><p dir="ltr">Node names are XML element names.</p>
</li><li><p dir="ltr">Nodes with no parameters use self-closing elements, e.g. <code>&lt;Jump /&gt;</code>.</p>
</li><li><p dir="ltr">Text-value nodes place their value directly inside the element.</p>
</li><li><p dir="ltr">Composite nodes contain other BT nodes directly as children.</p>
</li><li><p dir="ltr"><code>INTEGER</code> values must parse as C# <code>int</code>.</p>
</li><li><p dir="ltr"><code>FLOAT</code> values must parse as C# <code>float</code>.</p>
</li><li><p dir="ltr">Enum values are case-sensitive.</p>
</li><li><p dir="ltr">Sprite references use the format <code>CATEGORY.SPRITE_KEY</code>.<!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending-tail"--></p>
</li><li><p dir="ltr">There are <strong>35 supported BT node types</strong>.</p>
</li><li><p dir="ltr">Unknown element names cause the parser to throw an exception.</p>
</li></ul>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-2"--><hr>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-3"--><h1 dir="ltr">1. Composite Nodes</h1>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-4"--><p dir="ltr">Composite nodes<!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending-tail"--> accept zero or more BT nodes as direct children.</p>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-5"--><h2 dir="ltr"><code>RestartSequencer</code></h2>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-6"--><p dir="ltr">Restarts its sequencing behavior.</p>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-7"--><h3 dir="ltr">Syntax</h3>
<!--?end--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-8"--><pre dir="ltr"><code>&lt;RestartSequencer&gt;
    &lt;!-- BT nodes --&gt;
&lt;/RestartSequencer&gt;
</code></pre>
<h3 dir="ltr">Children</h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-9"--><ul><li><p dir="ltr">Optional: zero or more BT nodes.</p>
</li></ul>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-10"--><hr>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-11"--><h2 dir="ltr"><code>Selector</code></h2>
<p dir="ltr">Runs/selects child nodes according to the <code>BTselector</code> implementation.</p>
<h3 dir="ltr">Syntax</h3>
<pre dir="ltr"><code>&lt;Selector&gt;
    &lt;!-- BT nodes --&gt;
&lt;/Selector&gt;
</code></pre>
<h3 dir="ltr">Children</h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-12"--><ul><li><p dir="ltr">Optional: zero or more BT nodes.</p>
</li></ul>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-13"--><hr>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-14"--><h2 dir="ltr"><code>SequenceOnce</code></h2>
<p dir="ltr">Executes its children as a sequence.</p>
<h3 dir="ltr">Syntax</h3>
<pre dir="ltr"><code>&lt;SequenceOnce&gt;
    &lt;!-- BT nodes --&gt;
&lt;/SequenceOnce&gt;
</code></pre>
<h3 dir="ltr">Children</h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-15"--><ul><li><p dir="ltr">Optional: zero or more BT nodes.</p>
</li></ul>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-16"--><hr>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-17"--><h2 dir="ltr"><code>Sequencer</code></h2>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-18"--><p dir="ltr">Executes child nodes sequentially.</p>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-19"--><h3 dir="ltr">Syntax</h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-20"--><pre dir="ltr"><code>&lt;Sequencer&gt;
    &lt;!-- BT nodes --&gt;
&lt;/Sequencer&gt;
</code></pre>
<h3 dir="ltr">Children</h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-21"--><ul><li><p dir="ltr">Optional: zero or more BT nodes.</p>
</li></ul>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-22"--><hr>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-23"--><h2 dir="ltr"><code>Simultaneous</code></h2>
<p dir="ltr">Runs child nodes simultaneously.</p>
<h3 dir="ltr">Syntax</h3>
<pre dir="ltr"><code>&lt;Simultaneous&gt;
    &lt;!-- BT nodes --&gt;
&lt;/Simultaneous&gt;
</code></pre>
<h3 dir="ltr">Children</h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-24"--><ul><li><p dir="ltr">Optional: zero or more BT nodes.</p>
</li></ul>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-25"--><hr>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-26"--><h2 dir="ltr"><code>RandomSelector</code></h2>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-27"--><p dir="ltr">Selects children randomly according to the <code>BTrandomSelector</code> implementation.</p>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-28"--><h3 dir="ltr">Syntax</h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-29"--><pre dir="ltr"><code>&lt;RandomSelector&gt;
    &lt;!-- BT nodes --&gt;
&lt;/RandomSelector&gt;
</code></pre>
<h3 dir="ltr">Children</h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-30"--><ul><li><p dir="ltr">Optional: zero or more BT nodes.</p>
</li></ul>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-31"--><hr>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-32"--><h2 dir="ltr"><code>RunAllAnySuccess</code></h2>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-33"--><p dir="ltr">Runs all children and<!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending-tail"--> succeeds when any child succeeds.</p>
<h3 dir="ltr">Syntax</h3>
<pre dir="ltr"><code>&lt;RunAllAnySuccess&gt;
    &lt;!-- BT nodes --&gt;
&lt;/RunAllAnySuccess&gt;
</code></pre>
<h3 dir="ltr">Children</h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-34"--><ul><li><p dir="ltr">Optional: zero or more BT nodes.</p>
</li></ul>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-35"--><hr>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-36"--><h1 dir="ltr">2. Animation Nodes</h1>
<h2 dir="ltr"><code>CoupleAnim</code></h2>
<p dir="ltr">Creates a couple walking animation.</p>
<h3 dir="ltr">Required elements</h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-37"--><ul><li><p dir="ltr"><code>WalkOne</code> — sprite reference.</p>
</li><li><p dir="ltr"><code>WalkTwo</code> — sprite reference.</p>
</li><li><p dir="ltr"><code>WalkSmear</code> — sprite reference.</p>
</li></ul>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-38"--><h3 dir="ltr">Optional elements</h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-39"--><ul><li><p dir="ltr"><code>Speed</code> — integer. Defaults to <code>1</code> when missing or invalid.</p>
</li></ul>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-40"--><h3 dir="ltr">Syntax</h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-41"--><pre dir="ltr"><code>&lt;CoupleAnim&gt;
    &lt;WalkOne&gt;SPRITE&lt;/WalkOne&gt;
    &lt;WalkTwo&gt;SPRITE&lt;/WalkTwo&gt;
    &lt;WalkSmear&gt;SPRITE&lt;/WalkSmear&gt;
    &lt;Speed&gt;1&lt;/Speed&gt;
&lt;/CoupleAnim&gt;
</code></pre>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-42"--><h3 dir="ltr">Example<!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending-tail"--></h3>
<!--?end--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-43"--><pre dir="ltr"><code>&lt;CoupleAnim&gt;
    &lt;WalkOne&gt;BabeCouple.WalkLeft_0&lt;/WalkOne&gt;
    &lt;WalkTwo&gt;BabeCouple.WalkLeft_1&lt;/WalkTwo&gt;
    &lt;WalkSmear&gt;BabeCouple.WalkLeft_2&lt;/WalkSmear&gt;
    &lt;Speed&gt;2&lt;/Speed&gt;
&lt;/CoupleAnim&gt;
</code></pre>
<hr>
<h2 dir="ltr"><code>IdleAnim</code></h2>
<p dir="ltr">Creates an idle animation node.</p>
<h3 dir="ltr">Syntax</h3>
<pre dir="ltr"><code>&lt;IdleAnim /&gt;
</code></pre>
<h3 dir="ltr">Parameters</h3>
<p dir="ltr">None.</p>
<hr>
<h1 dir="ltr">3. Logic / Evaluation Nodes</h1>
<h2 dir="ltr"><code>Evaluator</code></h2>
<p dir="ltr">Evaluates a condition and executes a function based on the evaluation.</p>
<h3 dir="ltr">Required elements</h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-44"--><ul><li><p dir="ltr"><code>Condition</code></p>
</li><li><p dir="ltr"><code>Func</code></p>
</li></ul>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-45"--><p dir="ltr">Each wrapper must contain at least one BT node.</p>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-46"--><h3 dir="ltr">Syntax</h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-47"--><pre dir="ltr"><code>&lt;Evaluator&gt;
    &lt;Condition&gt;
        &lt;BT_NODE /&gt;
    &lt;/Condition&gt;
    &lt;Func&gt;
        &lt;BT_NODE /&gt;
    &lt;/Func&gt;
&lt;/Evaluator&gt;
</code></pre>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-48"--><h3 dir="ltr">Example</h3>
<!--?end--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-49"--><pre dir="ltr"><code>&lt;Evaluator&gt;
    &lt;Condition&gt;
        &lt;CheckBBKey&gt;
            &lt;Key&gt;HasCrown&lt;/Key&gt;
            &lt;Value&gt;1&lt;/Value&gt;
        &lt;/CheckBBKey&gt;
    &lt;/Condition&gt;
    &lt;Func&gt;
        &lt;PutOnCrown /&gt;
    &lt;/Func&gt;
&lt;/Evaluator&gt;
</code></pre>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-50"--><p dir="ltr">Only the <strong>first child</strong> of <code>Condition</code> and <code>Func</code> is consumed by the<!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending-tail"--> parser.</p>
<hr>
<h2 dir="ltr"><code>StaticNode</code></h2>
<p dir="ltr">Returns a fixed <code>BTresult</code> while wrapping another BT node.</p>
<h3 dir="ltr">Required</h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-51"--><ul><li><p dir="ltr"><code>Result</code></p>
</li><li><p dir="ltr">One BT node other than <code>Result</code>.</p>
</li></ul>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-52"--><h3 dir="ltr"><code>Result</code> values</h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-53"--><pre dir="ltr"><code>Running
Success
Failure
NULL
</code></pre>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-54"--><h3 dir="ltr">Syntax</h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-55"--><pre dir="ltr"><code>&lt;StaticNode&gt;
    &lt;Result&gt;Success&lt;/Result&gt;
    &lt;BT_NODE /&gt;
&lt;/StaticNode&gt;
</code></pre>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-56"--><h3 dir="ltr">Example</h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-57"--><pre dir="ltr"><code>&lt;StaticNode&gt;
    &lt;Result&gt;Success&lt;/Result&gt;
    &lt;Jump /&gt;
&lt;/StaticNode&gt;
</code></pre>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-58"--><p dir="ltr">The parser searches<!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending-tail"--> for the first child whose name is <strong>not</strong> <code>Result</code>.</p>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-59"--><hr>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-60"--><h2 dir="ltr"><code>SetBBKeyNode</code></h2>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-61"--><p dir="ltr">Sets a blackboard key to an integer value.</p>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-62"--><h3 dir="ltr">Required elements</h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-63"--><ul><li><p dir="ltr"><code>Key</code> — string.</p>
</li><li><p dir="ltr"><code>Value</code> — integer.</p>
</li></ul>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-64"--><h3 dir="ltr">Syntax</h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-65"--><pre dir="ltr"><code>&lt;SetBBKeyNode&gt;
    &lt;Key&gt;KEY_NAME&lt;/Key&gt;
    &lt;Value&gt;INTEGER&lt;/Value&gt;
&lt;/SetBBKeyNode&gt;
</code></pre>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-66"--><h3 dir="ltr">Example</h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-67"--><pre dir="ltr"><code>&lt;SetBBKeyNode&gt;
    &lt;Key&gt;HasCrown&lt;/Key&gt;
    &lt;Value&gt;1&lt;/Value&gt;
&lt;/SetBBKeyNode&gt;
</code></pre>
<hr>
<h2 dir="ltr"><code>CheckBBKey</code></h2>
<p dir="ltr">Checks a blackboard key against an integer value.</p>
<h3 dir="ltr">Required elements</h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-68"--><ul><li><p dir="ltr"><code>Key</code> — string.</p>
</li><li><p dir="ltr"><code>Value</code> — integer.</p>
</li></ul>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-69"--><h3 dir="ltr">Syntax</h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-70"--><pre dir="ltr"><code>&lt;CheckBBKey&gt;
    &lt;Key&gt;KEY_NAME&lt;/Key&gt;
    &lt;Value&gt;INTEGER&lt;/Value&gt;
&lt;/CheckBBKey&gt;
</code></pre>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-71"--><h3 dir="ltr">Example</h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-72"--><pre dir="ltr"><code>&lt;CheckBBKey&gt;
    &lt;Key&gt;HasCrown&lt;/Key&gt;
    &lt;Value&gt;1&lt;/Value&gt;
&lt;/CheckBBKey&gt;
</code></pre>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-73"--><hr>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-74"--><h1 dir="ltr">4. Sprite Nodes</h1>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-75"--><h2 dir="ltr"><code>SetSpriteNode</code></h2>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-76"--><p dir="ltr">Sets the entity's sprite.</p>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-77"--><h3 dir="ltr">Value</h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-78"--><p dir="ltr">A sprite reference:</p>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-79"--><pre dir="ltr"><code>CATEGORY.SPRITE_KEY
</code></pre>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-80"--><h3 dir="ltr">Syntax</h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-81"--><pre dir="ltr"><code>&lt;SetSpriteNode&gt;CATEGORY.SPRITE_KEY&lt;/SetSpriteNode&gt;
</code></pre>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-82"--><h3 dir="ltr">Example</h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-83"--><pre dir="ltr"><code>&lt;SetSpriteNode&gt;Regular.idle&lt;/SetSpriteNode&gt;
</code></pre>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-84"--><hr>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-85"--><h2 dir="ltr"><code>GetSpriteNode</code></h2>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-86"--><p dir="ltr">Despite<!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending-tail"--> its name, this is implemented by the parser using <code>SetSpriteNode</code>. It therefore behaves as a sprite-setting node.</p>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-87"--><h3 dir="ltr">Value</h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-88"--><p dir="ltr">A sprite reference.</p>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-89"--><h3 dir="ltr">Syntax</h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-90"--><pre dir="ltr"><code>&lt;GetSpriteNode&gt;CATEGORY.SPRITE_KEY&lt;/GetSpriteNode&gt;
</code></pre>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-91"--><h3 dir="ltr">Example</h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-92"--><pre dir="ltr"><code>&lt;GetSpriteNode&gt;Babe.BabeKiss&lt;/GetSpriteNode&gt;
</code></pre>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-93"--><hr>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-94"--><h2 dir="ltr"><code>SetSpriteEffectNode</code></h2>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-95"--><p dir="ltr">Sets sprite rendering effects.</p>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-96"--><h3 dir="ltr">Value</h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-97"--><p dir="ltr">One of:</p>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-98"--><pre dir="ltr"><code>None
FlipHorizontally
FlipVertically
</code></pre>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-99"--><h3 dir="ltr">Syntax</h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-100"--><pre dir="ltr"><code>&lt;SetSpriteEffectNode&gt;FlipHorizontally&lt;/SetSpriteEffectNode&gt;
</code></pre>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-101"--><hr>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-102"--><h1 dir="ltr">5. Movement Nodes</h1>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-103"--><h2 dir="ltr"><code>Jump</code></h2>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-104"--><p dir="ltr">Makes the entity jump.</p>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-105"--><h3 dir="ltr">Syntax</h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-106"--><pre dir="ltr"><code>&lt;Jump /&gt;
</code></pre>
<h3 dir="ltr">Parameters</h3>
<p dir="ltr">None.</p>
<hr>
<h2 dir="ltr"><code>JumpInPlace</code></h2>
<p dir="ltr">Makes the entity jump in place.</p>
<h3 dir="ltr">Required elements</h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-107"--><ul><li><p dir="ltr"><code>Speed</code> — integer.</p>
</li></ul>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-108"--><h3 dir="ltr">Syntax</h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-109"--><pre dir="ltr"><code>&lt;JumpInPlace&gt;
    &lt;Speed&gt;INTEGER&lt;/Speed&gt;
&lt;/JumpInPlace&gt;
</code></pre>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-110"--><h3 dir="ltr">Example</h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-111"--><pre dir="ltr"><code>&lt;JumpInPlace&gt;
    &lt;Speed&gt;10&lt;/Speed&gt;
&lt;/JumpInPlace&gt;
</code></pre>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-112"--><hr>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-113"--><h2 dir="ltr"><code>JumpToTargetHeight</code></h2>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-114"--><p dir="ltr">Jumps toward a target height.</p>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-115"--><h3 dir="ltr">Required elements<!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending-tail"--></h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-116"--><ul><li><p dir="ltr"><code>Velocity</code> — float.</p>
</li><li><p dir="ltr"><code>TargetMove</code> — float.</p>
</li></ul>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-117"--><h3 dir="ltr">Syntax</h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-118"--><pre dir="ltr"><code>&lt;JumpToTargetHeight&gt;
    &lt;Velocity&gt;FLOAT&lt;/Velocity&gt;
    &lt;TargetMove&gt;FLOAT&lt;/TargetMove&gt;
&lt;/JumpToTargetHeight&gt;
</code></pre>
<h3 dir="ltr">Example</h3>
<pre dir="ltr"><code>&lt;JumpToTargetHeight&gt;
    &lt;Velocity&gt;12.5&lt;/Velocity&gt;
    &lt;TargetMove&gt;100.0&lt;/TargetMove&gt;
&lt;/JumpToTargetHeight&gt;
</code></pre>
<hr>
<h2 dir="ltr"><code>MoveNode</code></h2>
<p dir="ltr">Moves an entity for a specified number of repetitions.</p>
<h3 dir="ltr">Required elements</h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-119"--><ul><li><p dir="ltr"><code>Repetitions</code> — integer.</p>
</li><li><p dir="ltr"><code>DeltaMove</code></p>
<ul><li><p dir="ltr"><code>X</code> — float.</p>
</li><li><p dir="ltr"><code>Y</code> — float.</p>
</li></ul>
</li></ul>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-120"--><h3 dir="ltr">Syntax</h3>
<!--?end--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-121"--><pre dir="ltr"><code>&lt;MoveNode&gt;
    &lt;Repetitions&gt;INTEGER&lt;/Repetitions&gt;
    &lt;DeltaMove&gt;
        &lt;X&gt;FLOAT&lt;/X&gt;
        &lt;Y&gt;FLOAT&lt;/Y&gt;
    &lt;/DeltaMove&gt;
&lt;/MoveNode&gt;
</code></pre>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-122"--><h3 dir="ltr">Example</h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-123"--><pre dir="ltr"><code>&lt;MoveNode&gt;
    &lt;Repetitions&gt;30&lt;/Repetitions&gt;
    &lt;DeltaMove&gt;
        &lt;X&gt;2.0&lt;/X&gt;
        &lt;Y&gt;0.0&lt;/Y&gt;
    &lt;/DeltaMove&gt;
&lt;/MoveNode&gt;
</code></pre>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-124"--><hr>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-125"--><h2 dir="ltr"><code>EndingScroll</code></h2>
<p dir="ltr">Scrolls/moves the ending for a specified number of repetitions.</p>
<h3 dir="ltr">Required elements</h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-126"--><ul><li><p dir="ltr"><code>Step</code></p>
<ul><li><p dir="ltr"><code>X</code> — float.</p>
</li><li><p dir="ltr"><code>Y</code> — float.</p>
</li></ul>
</li><li><p dir="ltr"><code>Repetitions</code> — integer.</p>
</li></ul>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-127"--><h3 dir="ltr">Syntax</h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-128"--><pre dir="ltr"><code>&lt;EndingScroll&gt;
    &lt;Step&gt;
        &lt;X&gt;FLOAT&lt;/X&gt;
        &lt;Y&gt;FLOAT&lt;/Y&gt;
    &lt;/Step&gt;
    &lt;Repetitions&gt;INTEGER&lt;/Repetitions&gt;
&lt;/EndingScroll&gt;
</code></pre>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-129"--><h3 dir="ltr">Example</h3>
<!--?end--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-130"--><pre dir="ltr"><code>&lt;EndingScroll&gt;
    &lt;Step&gt;
        &lt;X&gt;0.0&lt;/X&gt;
        &lt;Y&gt;-2.0&lt;/Y&gt;
    &lt;/Step&gt;
    &lt;Repetitions&gt;60&lt;/Repetitions&gt;
&lt;/EndingScroll&gt;
</code></pre>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-131"--><hr>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-132"--><h2 dir="ltr"><code>FallDown</code></h2>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-133"--><p dir="ltr">Makes the entity fall down.</p>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-134"--><h3 dir="ltr">Syntax</h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-135"--><pre dir="ltr"><code>&lt;FallDown /&gt;
</code></pre>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-136"--><hr>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-137"--><h1 dir="ltr">6. Timing / Event Nodes</h1>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-138"--><h2 dir="ltr"><code>PauseNode</code></h2>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-139"--><p dir="ltr">Pauses execution for a duration.</p>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-140"--><h3 dir="ltr">Value</h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-141"--><p dir="ltr">Floating-point number.</p>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-142"--><h3 dir="ltr">Syntax</h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-143"--><pre dir="ltr"><code>&lt;PauseNode&gt;FLOAT&lt;/PauseNode&gt;
</code></pre>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-144"--><h3 dir="ltr">Example</h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-145"--><pre dir="ltr"><code>&lt;PauseNode&gt;1.5&lt;/PauseNode&gt;
</code></pre>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-146"--><hr>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-147"--><h2 dir="ltr"><code>ReceiverWaitNode</code></h2>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-148"--><p dir="ltr">Waits for a receiver/event.</p>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-149"--><h3 dir="ltr">Value</h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-150"--><p dir="ltr">String.</p>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-151"--><h3 dir="ltr">Syntax</h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-152"--><pre dir="ltr"><code>&lt;ReceiverWaitNode&gt;RECEIVER_NAME&lt;/ReceiverWaitNode&gt;
</code></pre>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-153"--><hr>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-154"--><h2 dir="ltr"><code>BroadcastNode</code></h2>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-155"--><p dir="ltr">Broadcasts<!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending-tail"--> an event.</p>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-156"--><h3 dir="ltr">Value</h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-157"--><p dir="ltr">String.</p>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-158"--><h3 dir="ltr">Syntax</h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-159"--><pre dir="ltr"><code>&lt;BroadcastNode&gt;EVENT_NAME&lt;/BroadcastNode&gt;
</code></pre>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-160"--><hr>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-161"--><h2 dir="ltr"><code>PlayEventSFX</code></h2>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-162"--><p dir="ltr">Plays an event-based sound effect.</p>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-163"--><h3 dir="ltr">Value</h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-164"--><p dir="ltr">String.</p>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-165"--><h3 dir="ltr">Syntax</h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-166"--><pre dir="ltr"><code>&lt;PlayEventSFX&gt;EVENT_NAME&lt;/PlayEventSFX&gt;
</code></pre>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-167"--><p dir="ltr">The parser itself does not restrict<!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending-tail"--> the value.</p>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-168"--><hr>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-169"--><h1 dir="ltr">7. Sound Effects</h1>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-170"--><h2 dir="ltr"><code>PlaySFX</code></h2>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-171"--><p dir="ltr">Plays a predefined game sound.</p>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-172"--><h3 dir="ltr">Syntax<!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending-tail"--></h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-173"--><pre dir="ltr"><code>&lt;PlaySFX&gt;SOUND&lt;/PlaySFX&gt;
</code></pre>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-174"--><h3 dir="ltr">Valid values</h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-175"--><h4 dir="ltr">Babe</h4>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-176"--><pre dir="ltr"><code>Babe.Jump
Babe.Kiss
Babe.Mou
Babe.Pickup
Babe.Scream
Babe.Surprised
</code></pre>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-177"--><h4 dir="ltr">Menu</h4>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-178"--><pre dir="ltr"><code>Menu.CursorMove
Menu.Select
Menu.MenuOpen
Menu.MenuFail
Menu.TitleHit
</code></pre>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-179"--><h4 dir="ltr">Music</h4>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-180"--><pre dir="ltr"><code>Music.TitleScreen
Music.Opening
Music.Ending
Music.Ending2
Music.Ending3
</code></pre>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-181"--><h4 dir="ltr">Player</h4>
<!--?end--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-182"--><pre dir="ltr"><code>Player.Jump
Player.Land
Player.Bump
Player.Splat
Player.IceJump
Player.IceLand
Player.SnowJump
Player.SnowLand
Player.SnowSplat
Player.IronLand
Player.IronSplat
Player.WaterJump
Player.WaterLand
Player.WaterBump
Player.WaterSplat
Player.SandLand
Player.EndingParasol
</code></pre>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-183"--><h3 dir="ltr">Example</h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-184"--><pre dir="ltr"><code>&lt;PlaySFX&gt;Babe.Kiss&lt;/PlaySFX&gt;
</code></pre>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-185"--><p dir="ltr">An unrecognized sound name causes<!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending-tail"--> the parser to throw an exception.</p>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-186"--><hr>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-187"--><h1 dir="ltr">8. Item Nodes</h1>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-188"--><h2 dir="ltr"><code>GiveWearableItemNode</code></h2>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-189"--><p dir="ltr">Gives the<!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending-tail"--> specified item.</p>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-190"--><h3 dir="ltr">Value</h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-191"--><p dir="ltr">One of the following <code>Items</code> enum values:</p>
<!--?end--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-192"--><pre dir="ltr"><code>Crown
Shoes
GoldRing
CrownNBP
Ruby
SnakeRing
GiantBoots
Silver
Cap
GnomeHat
Tunic
YellowShoes
CrownOwl
CapeOwl
BabeGhostItem
GhostFragment
Shroom
BugNote
NULL
</code></pre>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-193"--><h3 dir="ltr">Syntax</h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-194"--><pre dir="ltr"><code>&lt;GiveWearableItemNode&gt;ITEM&lt;/GiveWearableItemNode&gt;
</code></pre>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-195"--><h3 dir="ltr">Examples</h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-196"--><pre dir="ltr"><code>&lt;GiveWearableItemNode&gt;Crown&lt;/GiveWearableItemNode&gt;
</code></pre>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-197"--><pre dir="ltr"><code>&lt;GiveWearableItemNode&gt;GhostFragment&lt;/GiveWearableItemNode&gt;
</code></pre>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-198"--><hr>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-199"--><h2 dir="ltr"><code>GiveCrownNBP</code></h2>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-200"--><p dir="ltr">Gives <code>Items.CrownNBP</code>.</p>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-201"--><h3 dir="ltr">Syntax</h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-202"--><pre dir="ltr"><code>&lt;GiveCrownNBP /&gt;
</code></pre>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-203"--><p dir="ltr">No<!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending-tail"--> value is required.</p>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-204"--><hr>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-205"--><h2 dir="ltr"><code>PutOnCrown</code></h2>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-206"--><p dir="ltr">Gives <code>Items.Crown</code>.</p>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-207"--><h3 dir="ltr">Syntax</h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-208"--><pre dir="ltr"><code>&lt;PutOnCrown /&gt;
</code></pre>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-209"--><p dir="ltr">No value is required.</p>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-210"--><hr>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-211"--><h1 dir="ltr">9. Other Action Nodes</h1>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-212"--><h2 dir="ltr"><code>SuicideNode</code></h2>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-213"--><p dir="ltr">Creates a suicide action node for the current<!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending-tail"--> entity.</p>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-214"--><h3 dir="ltr">Syntax</h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-215"--><pre dir="ltr"><code>&lt;SuicideNode /&gt;
</code></pre>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-216"--><hr>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-217"--><h2 dir="ltr"><code>EndNode</code></h2>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-218"--><p dir="ltr">Ends the behaviour tree/action.</p>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-219"--><h3 dir="ltr">Syntax</h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-220"--><pre dir="ltr"><code>&lt;EndNode /&gt;
</code></pre>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-221"--><hr>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-222"--><h2 dir="ltr"><code>SpawnLightning</code></h2>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-223"--><p dir="ltr">Creates the game's Owl King <code>SpawnLightning</code> node.</p>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-224"--><h3 dir="ltr">Syntax</h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-225"--><pre dir="ltr"><code>&lt;SpawnLightning /&gt;
</code></pre>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-226"--><p dir="ltr">No XML parameters are required.</p>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-227"--><hr>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-228"--><h1 dir="ltr">10. Ending-Specific Nodes</h1>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-229"--><h2 dir="ltr"><code>CherubsDeliver</code></h2>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-230"--><p dir="ltr">Creates the appropriate<!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending-tail"--> cherub-delivery node based on the selected ending.</p>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-231"--><h3 dir="ltr">Syntax</h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-232"--><pre dir="ltr"><code>&lt;CherubsDeliver /&gt;
</code></pre>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-233"--><h3 dir="ltr">Supported endings<!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending-tail"--></h3>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-234"--><div dir="auto"><div>
Ending | Supported
-- | --
MainBabe | Yes
NewBabePlus | Yes
GhostOfTheBabe | No


</div></div><!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-272"--><h2 dir="ltr">Parser<!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending-tail"-->-validity notes</h2>
<!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-273"--><p dir="ltr">There are a few behaviors worth documenting explicitly<!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending-tail"-->:</p>
<!--?end--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-block-274"--><ul><li><p dir="ltr"><strong><code>Speed</code> on <code>CoupleAnim</code> is optional.</strong> Missing or non-integer values result in <code>Speed = 1</code>.</p>
</li><li><p dir="ltr"><strong>All other explicitly accessed child elements are effectively required.</strong> Missing elements generally result in a null-reference exception.<!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending-tail"--></p>
</li><li><p dir="ltr">Numeric values parsed with <code>int.Parse</code>/<code>float.Parse</code> are not optional.</p>
</li><li><p dir="ltr"><code>PlaySFX</code> only accepts the explicitly listed sound names.</p>
</li><li><p dir="ltr"><code>GiveWearableItemNode</code> accepts the supplied <code>Items</code> enum names.</p>
</li><li><p dir="ltr">Sprite references must contain a supported category followed by a valid key, separated by <code>.</code>.</p>
</li><li><p dir="ltr"><code>CherubsDeliver</code> and <code>CherubsEscape</code> are unavailable for <code>GhostOfTheBabe</code>.</p>
</li><li><p dir="ltr">The commented-out <code>IsBirdDone</code> case is <strong>not supported</strong> and should not be documented as a usable node.</p>
</li><li><p dir="ltr"><code>GetSpriteNode</code> is currently implemented as <code>SetSpriteNode</code>; despite its name, it does not perform a distinct "get sprite" operation.</p>
</li><li><p dir="ltr">Composite nodes parse their direct children recursively, so <strong>any supported BT node can generally be nested inside a composite</strong>.</p>
</li><li><p dir="ltr"><code>Evaluator</code> is structurally special: <code>Condition</code> and <code>Func</code> are wrappers containing their respective BT node.</p>
</li><li><p dir="ltr"><code>StaticNode</code> is also structurally special: <code>Result</code> is metadata and the first non-<code>Result</code> child becomes its wrapped BT node.</p>
</li></ul>
<!--?end--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-committed-tail"--><!--?end--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?start name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending"--><!--?marker name="assistant-pending-9028594e-39c0-423f-820e-d6753f4728e7-pending-tail"--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--><!--?end--></body></html><!--EndFragment-->
</body>
</html>