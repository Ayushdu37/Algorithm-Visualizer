<h1 id="algorithms-visualizer">Algorithms-Visualizer</h1>
<p>
  A web project for visualizing classic Data Structures &amp; Algorithms.
  It lets you see how sorting and pathfinding algorithms work through interactive animations.
</p>

<h2 id="tech">Tech Stack</h2>
<ul>
  <li>HTML &amp; CSS (no frameworks)</li>
  <li>TypeScript</li>
</ul>

<h2 id="prereq">Pre-requisites</h2>
<ol>
  <li>Install <a href="https://nodejs.org/" target="_blank" rel="noopener noreferrer">Node.js</a>.</li>
  <li>Install TypeScript globally:</li>
</ol>

<pre><code>npm install -g typescript
</code></pre>

<h2 id="run">How to Run</h2>
<ol>
  <li>Open the project folder in your terminal.</li>
  <li>Start the TypeScript watcher to compile on save:</li>
</ol>

<pre><code>tsc --watch
</code></pre>

<p><em>Note:</em> The watcher automatically compiles TypeScript to JavaScript whenever you save files.</p>

<p>
  Can’t run locally? View the demo here:
  <a href="https://tpspace.github.io/Algorithms-Visualizer/" target="_blank" rel="noopener noreferrer">
    Live Demo
  </a>
</p>

<h2 id="features">Features</h2>

<h3>Sorting Algorithms</h3>
<ul>
  <li>Visualize sorting via a “Books in a Library” metaphor (goal: alphabetical order).</li>
  <li>Controls for algorithm selection, visualization speed, item count, and worst case.</li>
  <li><strong>Supported:</strong> Bubble Sort, Selection Sort, Insertion Sort, Quick Sort.</li>
</ul>

<h3>Pathfinding Algorithms</h3>
<ul>
  <li>Visualize pathfinding on a drawable maze (set start/end and draw walls).</li>
  <li>Controls for algorithm selection and visualization speed.</li>
  <li><strong>Supported:</strong> Depth-First Search (DFS), Breadth-First Search (BFS).</li>
</ul>

<h2 id="screens">Screenshots</h2>
<p>
  <img alt="The Library" src="https://imgur.com/C3tMUqv.png" />
  <br />
  <em>The Library (Sorting)</em>
</p>
<p>
  <img alt="Path Finding" src="https://imgur.com/m0nlZtu.png" />
  <br />
  <em>Pathfinding on a Maze</em>
</p>

<h2 id="contribute">Contributing</h2>
<p>
  Issues and pull requests are welcome. If you’re from IU or just curious about algorithms,
  feel free to fork the repo and improve visualizations, add new algorithms, or refine UI/UX.
</p>

<h2 id="license">License</h2>
<p>
  This project is open-source. Use it for learning, teaching, or extending with credit to the original project.
</p>
