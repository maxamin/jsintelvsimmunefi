<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8" />
    <base href="https://adr.decentraland.org" />
    <meta name="apple-mobile-web-app-capable" content="yes" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />

    <title>Architecture Decision Records</title>

    <meta name="description" content="" />
    <meta name="keywords" content="" />

    <meta name="HandheldFriendly" content="True" />
    <meta name="MobileOptimized" content="320" />

    <!-- rel prev and next -->
    <link rel="stylesheet" href="https://adr.decentraland.org/main.css" />

    <link rel="icon" href="https://decentraland.org/favicon-32x32.png" type="image/png" />
    <link rel="icon" href="https://decentraland.org/favicon.svg" type="image/svg+xml" />

    <!-- Canonical link tag -->
    <link rel="canonical" href="https://adr.decentraland.org/" />

    <meta property="og:type" content="website" />
    <meta property="og:url" content="https://adr.decentraland.org/" />
    <meta property="og:title" content="Architecture Decision Records" />
    <meta property="og:image" content="https://decentraland.org/favicon.svg" />
    <meta property="og:description" content="" />
    <meta property="og:site_name" content="Decentraland ADR & RFC" />
    <meta property="og:locale" content="en-us" />

    <script>
      !(function () {
        var analytics = (window.analytics = window.analytics || [])
        if (!analytics.initialize)
          if (analytics.invoked)
            window.console && console.error && console.error("Segment snippet included twice.")
          else {
            analytics.invoked = !0
            analytics.methods = [
              "trackSubmit",
              "trackClick",
              "trackLink",
              "trackForm",
              "pageview",
              "identify",
              "reset",
              "group",
              "track",
              "ready",
              "alias",
              "debug",
              "page",
              "once",
              "off",
              "on",
              "addSourceMiddleware",
              "addIntegrationMiddleware",
              "setAnonymousId",
              "addDestinationMiddleware",
            ]
            analytics.factory = function (e) {
              return function () {
                var t = Array.prototype.slice.call(arguments)
                t.unshift(e)
                analytics.push(t)
                return analytics
              }
            }
            for (var e = 0; e < analytics.methods.length; e++) {
              var key = analytics.methods[e]
              analytics[key] = analytics.factory(key)
            }
            analytics.load = function (key, e) {
              var t = document.createElement("script")
              t.type = "text/javascript"
              t.async = !0
              t.src = "https://cdn.segment.com/analytics.js/v1/" + key + "/analytics.min.js"
              var n = document.getElementsByTagName("script")[0]
              n.parentNode.insertBefore(t, n)
              analytics._loadOptions = e
            }
            analytics._writeKey = "0ZQ80U27nML5VsBbQzqO7CfJteJ7h6NG"
            analytics.SNIPPET_VERSION = "4.15.3"
            analytics.load("0ZQ80U27nML5VsBbQzqO7CfJteJ7h6NG")
            analytics.page()
          }
      })()
    </script>
  </head>
  <body class="toc-inline">
    <main role="main">
      <header role="banner">
        <nav role="navigation">
          <a href="/">Home</a>
        </nav>
      </header>
      <section>
        <h1>Architecture Decision Records</h1>

        <h2>
          <a id="what-is-an-adr" class="anchor" aria-hidden="true" href="#what-is-an-adr"></a>What
          is an ADR?
        </h2>
        <p>
          ADR stands for <em>Architecture Decision Record</em>. An ADR is a design document
          providing information to the Decentraland community, or describing a new feature for
          Decentraland or its processes or environment. The ADR should provide a concise technical
          specification of the feature and a rationale for the feature. The ADR author is
          responsible for building consensus within the community and documenting dissenting
          opinions.
        </p>
        <h2>
          <a id="how-do-adrs-work" class="anchor" aria-hidden="true" href="#how-do-adrs-work"></a
          >How do ADRs work?
        </h2>
        <p>
          Read <a href="/content/ADR-1-adr-process.md">the ADR explaining the rationale</a> for a
          detailed explanation.
        </p>
        <h3>
          <a id="adr-process" class="anchor" aria-hidden="true" href="#adr-process"></a>ADR Process
        </h3>
        <p>The following is the standardization process for all ADRs in all tracks:</p>
        <pre><code class="language-mermaid">flowchart TB
    Draft --&gt; Withdrawn
    Idea --&gt; Draft

    Review &lt;--&gt; Living
    Draft --&gt; Review

    Review &lt;--&gt; LastCall
    LastCall --&gt; Final

    Review --&gt; Withdrawn
    LastCall --&gt; Withdrawn
    
    LastCall &lt;--&gt; Stagnant
    Review &lt;--&gt; Stagnant
    Draft &lt;--&gt; Stagnant
    
    
    Final --&gt; Deprecated
    Living --&gt; Deprecated
</code></pre>
        <h2><a id="adr-types" class="anchor" aria-hidden="true" href="#adr-types"></a>ADR Types</h2>
        <p>There are three types of ADRs:</p>
        <ul>
          <li>
            <p>
              A <b>Standards Track</b> ADR describes any change that affects most or all
              Decentraland implementations, such as—a change to the synchronzation protocol, a
              change in deployments validity rules, proposed application standards/conventions, or
              any change or addition that affects the interoperability of applications using
              Decentraland. Standards Track ADRs consist of three parts—a design document, an
              implementation, and (if warranted) an update to the
              <a href="https://github.com/decentraland/yellowpaper">formal specification</a>.
            </p>
          </li>
          <li>
            <p>
              A <b>Meta</b> ADR describes a process surrounding Decentraland or proposes a change to
              (or an event in) a process. Process ADRs are like Standards Track ADRs but apply to
              areas other than the Decentraland protocol itself.
            </p>
          </li>
          <li>
            <p>
              An <b>RFC</b> describes a Decentraland design issue, or provides general guidelines or
              information to the Decentraland community. RFCs do not necessarily represent
              Decentraland community consensus or a recommendation, so users and implementers are
              free to ignore RFCs or follow their advice. Final --&gt; Deprecated
            </p>
          </li>
        </ul>

        <h1 title="all">List of ADRs</h1>

        <h2>Living</h2>
        <a
          href="https://adr.decentraland.org/adr/ADR-1"
          class="post-item"
          title="ADR documents specification &amp; process"
        >
          <div class="article-title status-Living">
            <span
              >ADR-1 - ADR documents specification &amp; process
              <span class="status">Living</span></span
            >
            <span class="type-label"
              ><span>Meta</span> <time datetime="2020-10-05T00:00:00.000Z">2020-10-05</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-6"
          class="post-item"
          title="Decentraland&#x27;s git style guide"
        >
          <div class="article-title status-Living">
            <span
              >ADR-6 - Decentraland&#x27;s git style guide <span class="status">Living</span></span
            >
            <span class="type-label"
              ><span>Meta</span> <time datetime="2020-10-16T00:00:00.000Z">2020-10-16</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-22"
          class="post-item"
          title="Quests Progress UI"
        >
          <div class="article-title status-Living">
            <span>ADR-22 - Quests Progress UI <span class="status">Living</span></span>
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2021-01-19T00:00:00.000Z">2021-01-19</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-28"
          class="post-item"
          title="Smart contract wallets and meta-transactions"
        >
          <div class="article-title status-Living">
            <span
              >ADR-28 - Smart contract wallets and meta-transactions
              <span class="status">Living</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2021-06-15T00:00:00.000Z">2021-06-15</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-30"
          class="post-item"
          title="Front and back end architecture for the Marketplace"
        >
          <div class="article-title status-Living">
            <span
              >ADR-30 - Front and back end architecture for the Marketplace
              <span class="status">Living</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2021-06-22T00:00:00.000Z">2021-06-22</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-32"
          class="post-item"
          title="Wearable Committee Reverts"
        >
          <div class="article-title status-Living">
            <span>ADR-32 - Wearable Committee Reverts <span class="status">Living</span></span>
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2021-07-02T00:00:00.000Z">2021-07-02</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-33"
          class="post-item"
          title="Collections v2 Bridge"
        >
          <div class="article-title status-Living">
            <span>ADR-33 - Collections v2 Bridge <span class="status">Living</span></span>
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2021-07-07T00:00:00.000Z">2021-07-07</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-34"
          class="post-item"
          title="Collections Technical Approval Flow"
        >
          <div class="article-title status-Living">
            <span
              >ADR-34 - Collections Technical Approval Flow <span class="status">Living</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2021-07-07T00:00:00.000Z">2021-07-07</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-35"
          class="post-item"
          title="Catalyst communication protocol optimizations"
        >
          <div class="article-title status-Living">
            <span
              >ADR-35 - Catalyst communication protocol optimizations
              <span class="status">Living</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2021-07-27T00:00:00.000Z">2021-07-27</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-39"
          class="post-item"
          title="DApps Blockchains Support"
        >
          <div class="article-title status-Living">
            <span>ADR-39 - DApps Blockchains Support <span class="status">Living</span></span>
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2021-08-10T00:00:00.000Z">2021-08-10</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-41"
          class="post-item"
          title="Collection Items Approval Flow Enhancement"
        >
          <div class="article-title status-Living">
            <span
              >ADR-41 - Collection Items Approval Flow Enhancement
              <span class="status">Living</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2021-09-06T00:00:00.000Z">2021-09-06</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-42"
          class="post-item"
          title="Third Party Integration"
        >
          <div class="article-title status-Living">
            <span>ADR-42 - Third Party Integration <span class="status">Living</span></span>
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2021-10-04T00:00:00.000Z">2021-10-04</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-44"
          class="post-item"
          title="Authentication mechanism for HTTP requests: Signed Fetch"
        >
          <div class="article-title status-Living">
            <span
              >ADR-44 - Authentication mechanism for HTTP requests: Signed Fetch
              <span class="status">Living</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2022-01-26T00:00:00.000Z">2022-01-26</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-45"
          class="post-item"
          title="Entity versioning and new validations for deployment"
        >
          <div class="article-title status-Living">
            <span
              >ADR-45 - Entity versioning and new validations for deployment
              <span class="status">Living</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2020-02-14T00:00:00.000Z">2020-02-14</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-46"
          class="post-item"
          title="Royalties Manager v1"
        >
          <div class="article-title status-Living">
            <span>ADR-46 - Royalties Manager v1 <span class="status">Living</span></span>
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2021-11-17T00:00:00.000Z">2021-11-17</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-47"
          class="post-item"
          title="Collections secondary marketplaces v2"
        >
          <div class="article-title status-Living">
            <span
              >ADR-47 - Collections secondary marketplaces v2
              <span class="status">Living</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2021-11-17T00:00:00.000Z">2021-11-17</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-48"
          class="post-item"
          title="Locking Collections in the builder"
        >
          <div class="article-title status-Living">
            <span
              >ADR-48 - Locking Collections in the builder <span class="status">Living</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2021-12-06T00:00:00.000Z">2021-12-06</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-51"
          class="post-item"
          title="Catalyst Content validations"
        >
          <div class="article-title status-Living">
            <span>ADR-51 - Catalyst Content validations <span class="status">Living</span></span>
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2022-02-02T00:00:00.000Z">2022-02-02</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-52"
          class="post-item"
          title="Content Server - New Synchronization"
        >
          <div class="article-title status-Living">
            <span
              >ADR-52 - Content Server - New Synchronization
              <span class="status">Living</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2021-12-20T00:00:00.000Z">2021-12-20</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-54"
          class="post-item"
          title="Use an Oracle for MANA pricing according to USD rate"
        >
          <div class="article-title status-Living">
            <span
              >ADR-54 - Use an Oracle for MANA pricing according to USD rate
              <span class="status">Living</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2022-01-24T00:00:00.000Z">2022-01-24</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-55"
          class="post-item"
          title="Third Party Curation With Merkle Tree"
        >
          <div class="article-title status-Living">
            <span
              >ADR-55 - Third Party Curation With Merkle Tree
              <span class="status">Living</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2022-01-26T00:00:00.000Z">2022-01-26</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-57"
          class="post-item"
          title="Avatar assembling instructions for visualization"
        >
          <div class="article-title status-Living">
            <span
              >ADR-57 - Avatar assembling instructions for visualization
              <span class="status">Living</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2022-01-27T00:00:00.000Z">2022-01-27</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-58"
          class="post-item"
          title="Third Party Collections Registry V2 (Merkle Tree)"
        >
          <div class="article-title status-Living">
            <span
              >ADR-58 - Third Party Collections Registry V2 (Merkle Tree)
              <span class="status">Living</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2022-06-07T00:00:00.000Z">2022-06-07</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-59"
          class="post-item"
          title="User Store catalyst entity"
        >
          <div class="article-title status-Living">
            <span>ADR-59 - User Store catalyst entity <span class="status">Living</span></span>
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2022-01-28T00:00:00.000Z">2022-01-28</time></span
            >
          </div>
        </a>
        <a href="https://adr.decentraland.org/adr/ADR-60" class="post-item" title="Skin wearables">
          <div class="article-title status-Living">
            <span>ADR-60 - Skin wearables <span class="status">Living</span></span>
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2022-02-04T00:00:00.000Z">2022-02-04</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-62"
          class="post-item"
          title="Merkle proofed entity deployments"
        >
          <div class="article-title status-Living">
            <span
              >ADR-62 - Merkle proofed entity deployments <span class="status">Living</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2022-03-16T00:00:00.000Z">2022-03-16</time></span
            >
          </div>
        </a>
        <a href="https://adr.decentraland.org/adr/ADR-63" class="post-item" title="Denylist format">
          <div class="article-title status-Living">
            <span>ADR-63 - Denylist format <span class="status">Living</span></span>
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2022-03-16T00:00:00.000Z">2022-03-16</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-68"
          class="post-item"
          title="Configuring wearables"
        >
          <div class="article-title status-Living">
            <span>ADR-68 - Configuring wearables <span class="status">Living</span></span>
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2022-05-10T00:00:00.000Z">2022-05-10</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-69"
          class="post-item"
          title="Importing wearables"
        >
          <div class="article-title status-Living">
            <span>ADR-69 - Importing wearables <span class="status">Living</span></span>
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2022-05-10T00:00:00.000Z">2022-05-10</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-70"
          class="post-item"
          title="Catalyst: New Communications Architecture"
        >
          <div class="article-title status-Living">
            <span
              >ADR-70 - Catalyst: New Communications Architecture
              <span class="status">Living</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2022-05-31T00:00:00.000Z">2022-05-31</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-71"
          class="post-item"
          title="Upgradable Collections"
        >
          <div class="article-title status-Living">
            <span>ADR-71 - Upgradable Collections <span class="status">Living</span></span>
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2022-05-31T00:00:00.000Z">2022-05-31</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-72"
          class="post-item"
          title="Ethereum API providers"
        >
          <div class="article-title status-Living">
            <span>ADR-72 - Ethereum API providers <span class="status">Living</span></span>
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2022-06-06T00:00:00.000Z">2022-06-06</time></span
            >
          </div>
        </a>
        <a href="https://adr.decentraland.org/adr/ADR-73" class="post-item" title="A/B testing">
          <div class="article-title status-Living">
            <span>ADR-73 - A/B testing <span class="status">Living</span></span>
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2022-06-14T00:00:00.000Z">2022-06-14</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-74"
          class="post-item"
          title="Add Emote schema and versioning"
        >
          <div class="article-title status-Living">
            <span>ADR-74 - Add Emote schema and versioning <span class="status">Living</span></span>
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2022-06-09T00:00:00.000Z">2022-06-09</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-75"
          class="post-item"
          title="Profile validations"
        >
          <div class="article-title status-Living">
            <span>ADR-75 - Profile validations <span class="status">Living</span></span>
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2022-06-10T00:00:00.000Z">2022-06-10</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-76"
          class="post-item"
          title="Enable searching entities by URN Third Party Collections"
        >
          <div class="article-title status-Living">
            <span
              >ADR-76 - Enable searching entities by URN Third Party Collections
              <span class="status">Living</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2022-04-04T00:00:00.000Z">2022-04-04</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-77"
          class="post-item"
          title="New endpoints to retrive pointers"
        >
          <div class="article-title status-Living">
            <span
              >ADR-77 - New endpoints to retrive pointers <span class="status">Living</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2022-04-04T00:00:00.000Z">2022-04-04</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-79"
          class="post-item"
          title="Method to download the content from an entity"
        >
          <div class="article-title status-Living">
            <span
              >ADR-79 - Method to download the content from an entity
              <span class="status">Living</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2022-09-18T00:00:00.000Z">2022-09-18</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-80"
          class="post-item"
          title="Entity schema &amp; virtual file system"
        >
          <div class="article-title status-Living">
            <span
              >ADR-80 - Entity schema &amp; virtual file system
              <span class="status">Living</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2022-09-18T00:00:00.000Z">2022-09-18</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-81"
          class="post-item"
          title="Minimum communications adapter"
        >
          <div class="article-title status-Living">
            <span>ADR-81 - Minimum communications adapter <span class="status">Living</span></span>
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2022-09-21T00:00:00.000Z">2022-09-21</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-83"
          class="post-item"
          title='Changing "Base resolution" configuration for web'
        >
          <div class="article-title status-Living">
            <span
              >ADR-83 - Changing &quot;Base resolution&quot; configuration for web
              <span class="status">Living</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2022-10-07T00:00:00.000Z">2022-10-07</time></span
            >
          </div>
        </a>
        <a href="https://adr.decentraland.org/adr/ADR-84" class="post-item" title="Crashbot">
          <div class="article-title status-Living">
            <span>ADR-84 - Crashbot <span class="status">Living</span></span>
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2022-09-21T00:00:00.000Z">2022-09-21</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-85"
          class="post-item"
          title="Profile Pictures"
        >
          <div class="article-title status-Living">
            <span>ADR-85 - Profile Pictures <span class="status">Living</span></span>
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2022-10-20T00:00:00.000Z">2022-10-20</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-86"
          class="post-item"
          title="Realm Picking Algorithm"
        >
          <div class="article-title status-Living">
            <span>ADR-86 - Realm Picking Algorithm <span class="status">Living</span></span>
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2022-11-03T00:00:00.000Z">2022-11-03</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-103"
          class="post-item"
          title="Content server synchronization protocol"
        >
          <div class="article-title status-Living">
            <span
              >ADR-103 - Content server synchronization protocol
              <span class="status">Living</span></span
            >
            <span class="type-label"
              ><span>RFC</span> <time datetime="2022-09-01T00:00:00.000Z">2022-09-01</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-104"
          class="post-item"
          title="Communications protocol for explorers"
        >
          <div class="article-title status-Living">
            <span
              >ADR-104 - Communications protocol for explorers
              <span class="status">Living</span></span
            >
            <span class="type-label"
              ><span>RFC</span> <time datetime="2022-09-14T00:00:00.000Z">2022-09-14</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-105"
          class="post-item"
          title="WebSocket based comms protocol"
        >
          <div class="article-title status-Living">
            <span>ADR-105 - WebSocket based comms protocol <span class="status">Living</span></span>
            <span class="type-label"
              ><span>RFC</span> <time datetime="2022-09-15T00:00:00.000Z">2022-09-15</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-108"
          class="post-item"
          title="Specific optimizers for explorer assets"
        >
          <div class="article-title status-Living">
            <span
              >ADR-108 - Specific optimizers for explorer assets
              <span class="status">Living</span></span
            >
            <span class="type-label"
              ><span>RFC</span> <time datetime="2022-09-21T00:00:00.000Z">2022-09-21</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-110"
          class="post-item"
          title="Realm description"
        >
          <div class="article-title status-Living">
            <span>ADR-110 - Realm description <span class="status">Living</span></span>
            <span class="type-label"
              ><span>RFC</span> <time datetime="2022-10-04T00:00:00.000Z">2022-10-04</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-111"
          class="post-item"
          title="Scene Preview Server"
        >
          <div class="article-title status-Living">
            <span>ADR-111 - Scene Preview Server <span class="status">Living</span></span>
            <span class="type-label"
              ><span>RFC</span> <time datetime="2022-09-28T00:00:00.000Z">2022-09-28</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-112"
          class="post-item"
          title="Onboarding experience as Portable Experience"
        >
          <div class="article-title status-Living">
            <span
              >ADR-112 - Onboarding experience as Portable Experience
              <span class="status">Living</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2022-10-05T00:00:00.000Z">2022-10-05</time></span
            >
          </div>
        </a>
        <a href="https://adr.decentraland.org/adr/ADR-113" class="post-item" title="Social service">
          <div class="article-title status-Living">
            <span>ADR-113 - Social service <span class="status">Living</span></span>
            <span class="type-label"
              ><span>RFC</span> <time datetime="2022-10-06T00:00:00.000Z">2022-10-06</time></span
            >
          </div>
        </a>
        <a href="https://adr.decentraland.org/adr/ADR-115" class="post-item" title="SDK Playground">
          <div class="article-title status-Living">
            <span>ADR-115 - SDK Playground <span class="status">Living</span></span>
            <span class="type-label"
              ><span>RFC</span> <time datetime="2022-11-01T00:00:00.000Z">2022-11-01</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-116"
          class="post-item"
          title="Content-Server Fast Bootstrapping"
        >
          <div class="article-title status-Living">
            <span
              >ADR-116 - Content-Server Fast Bootstrapping <span class="status">Living</span></span
            >
            <span class="type-label"
              ><span>RFC</span> <time datetime="2022-09-02T00:00:00.000Z">2022-09-02</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-117"
          class="post-item"
          title="CRDT protocol for scenes &amp; foundations for SDK7"
        >
          <div class="article-title status-Living">
            <span
              >ADR-117 - CRDT protocol for scenes &amp; foundations for SDK7
              <span class="status">Living</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2022-11-12T00:00:00.000Z">2022-11-12</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-123"
          class="post-item"
          title="Schema and serialization of SDK components"
        >
          <div class="article-title status-Living">
            <span
              >ADR-123 - Schema and serialization of SDK components
              <span class="status">Living</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2022-05-09T00:00:00.000Z">2022-05-09</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-124"
          class="post-item"
          title="Implementing flexbox-based UI for scenes"
        >
          <div class="article-title status-Living">
            <span
              >ADR-124 - Implementing flexbox-based UI for scenes
              <span class="status">Living</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2022-05-11T00:00:00.000Z">2022-05-11</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-125"
          class="post-item"
          title="User interface components for SDK 7"
        >
          <div class="article-title status-Living">
            <span
              >ADR-125 - User interface components for SDK 7
              <span class="status">Living</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2022-11-14T00:00:00.000Z">2022-11-14</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-133"
          class="post-item"
          title="Scene runtime definition"
        >
          <div class="article-title status-Living">
            <span>ADR-133 - Scene runtime definition <span class="status">Living</span></span>
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2022-11-17T00:00:00.000Z">2022-11-17</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-142"
          class="post-item"
          title="Technical Assessment for the Extended Passport"
        >
          <div class="article-title status-Living">
            <span
              >ADR-142 - Technical Assessment for the Extended Passport
              <span class="status">Living</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2022-11-25T00:00:00.000Z">2022-11-25</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-144"
          class="post-item"
          title="Realm resolution from connection string"
        >
          <div class="article-title status-Living">
            <span
              >ADR-144 - Realm resolution from connection string
              <span class="status">Living</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2022-12-13T00:00:00.000Z">2022-12-13</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-147"
          class="post-item"
          title="Upgrade AB Materials to Unity 2021"
        >
          <div class="article-title status-Living">
            <span
              >ADR-147 - Upgrade AB Materials to Unity 2021 <span class="status">Living</span></span
            >
            <span class="type-label"
              ><span>RFC</span> <time datetime="2022-12-02T00:00:00.000Z">2022-12-02</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-148"
          class="post-item"
          title="Synchronization of CRDT messages between scenes and Renderer"
        >
          <div class="article-title status-Living">
            <span
              >ADR-148 - Synchronization of CRDT messages between scenes and Renderer
              <span class="status">Living</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2022-12-08T00:00:00.000Z">2022-12-08</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-151"
          class="post-item"
          title="Rendering order for UI entities"
        >
          <div class="article-title status-Living">
            <span
              >ADR-151 - Rendering order for UI entities <span class="status">Living</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2022-12-14T00:00:00.000Z">2022-12-14</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-153"
          class="post-item"
          title="Transform SDK component"
        >
          <div class="article-title status-Living">
            <span>ADR-153 - Transform SDK component <span class="status">Living</span></span>
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2022-12-14T00:00:00.000Z">2022-12-14</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-165"
          class="post-item"
          title="Resolving component numbers for the scripting of the SDK"
        >
          <div class="article-title status-Living">
            <span
              >ADR-165 - Resolving component numbers for the scripting of the SDK
              <span class="status">Living</span></span
            >
            <span class="type-label"
              ><span>RFC</span> <time datetime="2023-01-04T00:00:00.000Z">2023-01-04</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-170"
          class="post-item"
          title="Subgraph Cloudflare Worker"
        >
          <div class="article-title status-Living">
            <span>ADR-170 - Subgraph Cloudflare Worker <span class="status">Living</span></span>
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2023-01-10T00:00:00.000Z">2023-01-10</time></span
            >
          </div>
        </a>
        <a href="https://adr.decentraland.org/adr/ADR-172" class="post-item" title="Rentals">
          <div class="article-title status-Living">
            <span>ADR-172 - Rentals <span class="status">Living</span></span>
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2023-01-10T00:00:00.000Z">2023-01-10</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-173"
          class="post-item"
          title="Scene deployments must not contain worldConfiguration section"
        >
          <div class="article-title status-Living">
            <span
              >ADR-173 - Scene deployments must not contain worldConfiguration section
              <span class="status">Living</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2023-01-11T00:00:00.000Z">2023-01-11</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-180"
          class="post-item"
          title="Communication protocols"
        >
          <div class="article-title status-Living">
            <span>ADR-180 - Communication protocols <span class="status">Living</span></span>
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2023-01-26T00:00:00.000Z">2023-01-26</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-189"
          class="post-item"
          title="Social Service M2"
        >
          <div class="article-title status-Living">
            <span>ADR-189 - Social Service M2 <span class="status">Living</span></span>
            <span class="type-label"
              ><span>RFC</span> <time datetime="2023-02-08T00:00:00.000Z">2023-02-08</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-192"
          class="post-item"
          title="Scene Bounds Checking"
        >
          <div class="article-title status-Living">
            <span>ADR-192 - Scene Bounds Checking <span class="status">Living</span></span>
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2023-03-02T00:00:00.000Z">2023-03-02</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-198"
          class="post-item"
          title="Billboard SDK Component"
        >
          <div class="article-title status-Living">
            <span>ADR-198 - Billboard SDK Component <span class="status">Living</span></span>
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2020-02-20T00:00:00.000Z">2020-02-20</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-200"
          class="post-item"
          title="Raycasting Component for SDK"
        >
          <div class="article-title status-Living">
            <span>ADR-200 - Raycasting Component for SDK <span class="status">Living</span></span>
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2023-03-14T00:00:00.000Z">2023-03-14</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-201"
          class="post-item"
          title="Lambdas Wearables API Analysis"
        >
          <div class="article-title status-Living">
            <span>ADR-201 - Lambdas Wearables API Analysis <span class="status">Living</span></span>
            <span class="type-label"
              ><span>RFC</span> <time datetime="2020-04-03T00:00:00.000Z">2020-04-03</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-202"
          class="post-item"
          title="Linked Wearables Implementation"
        >
          <div class="article-title status-Living">
            <span
              >ADR-202 - Linked Wearables Implementation <span class="status">Living</span></span
            >
            <span class="type-label"
              ><span>RFC</span> <time datetime="2024-08-21T00:00:00.000Z">2024-08-21</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-204"
          class="post-item"
          title="New Comms Architecture"
        >
          <div class="article-title status-Living">
            <span>ADR-204 - New Comms Architecture <span class="status">Living</span></span>
            <span class="type-label"
              ><span>RFC</span> <time datetime="2024-08-21T00:00:00.000Z">2024-08-21</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-205"
          class="post-item"
          title="Streaming Support"
        >
          <div class="article-title status-Living">
            <span>ADR-205 - Streaming Support <span class="status">Living</span></span>
            <span class="type-label"
              ><span>RFC</span> <time datetime="2025-05-28T00:00:00.000Z">2025-05-28</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-207"
          class="post-item"
          title="Content Addressable URNs for Decentraland"
        >
          <div class="article-title status-Living">
            <span
              >ADR-207 - Content Addressable URNs for Decentraland
              <span class="status">Living</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2023-04-10T00:00:00.000Z">2023-04-10</time></span
            >
          </div>
        </a>
        <a href="https://adr.decentraland.org/adr/ADR-208" class="post-item" title="Private Chat">
          <div class="article-title status-Living">
            <span>ADR-208 - Private Chat <span class="status">Living</span></span>
            <span class="type-label"
              ><span>RFC</span> <time datetime="2025-07-01T00:00:00.000Z">2025-07-01</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-214"
          class="post-item"
          title="PointerEvents SDK Component &amp; Input system"
        >
          <div class="article-title status-Living">
            <span
              >ADR-214 - PointerEvents SDK Component &amp; Input system
              <span class="status">Living</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2023-04-17T00:00:00.000Z">2023-04-17</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-215"
          class="post-item"
          title="GltfContainer SDK Component"
        >
          <div class="article-title status-Living">
            <span>ADR-215 - GltfContainer SDK Component <span class="status">Living</span></span>
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2020-02-20T00:00:00.000Z">2020-02-20</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-219"
          class="post-item"
          title="Reserved &amp; Static Entities"
        >
          <div class="article-title status-Living">
            <span>ADR-219 - Reserved &amp; Static Entities <span class="status">Living</span></span>
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2023-04-19T00:00:00.000Z">2023-04-19</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-231"
          class="post-item"
          title="Voting Power usage for High Rated Places and Marketplace Saved Items"
        >
          <div class="article-title status-Living">
            <span
              >ADR-231 - Voting Power usage for High Rated Places and Marketplace Saved Items
              <span class="status">Living</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2023-05-09T00:00:00.000Z">2023-05-09</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-237"
          class="post-item"
          title="SDK 7 Custom UI Components"
        >
          <div class="article-title status-Living">
            <span>ADR-237 - SDK 7 Custom UI Components <span class="status">Living</span></span>
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2023-05-23T00:00:00.000Z">2023-05-23</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-239"
          class="post-item"
          title="Avatar Assembly Changes"
        >
          <div class="article-title status-Living">
            <span>ADR-239 - Avatar Assembly Changes <span class="status">Living</span></span>
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2023-06-01T00:00:00.000Z">2023-06-01</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-244"
          class="post-item"
          title="Extended Content Addressable URNs for Decentraland minted items"
        >
          <div class="article-title status-Living">
            <span
              >ADR-244 - Extended Content Addressable URNs for Decentraland minted items
              <span class="status">Living</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2023-07-28T00:00:00.000Z">2023-07-28</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-245"
          class="post-item"
          title="Player Components"
        >
          <div class="article-title status-Living">
            <span>ADR-245 - Player Components <span class="status">Living</span></span>
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2023-08-22T00:00:00.000Z">2023-08-22</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-246"
          class="post-item"
          title="Update Max Size for Skins and Thumbnail Validation for Wearables"
        >
          <div class="article-title status-Living">
            <span
              >ADR-246 - Update Max Size for Skins and Thumbnail Validation for Wearables
              <span class="status">Living</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2024-04-23T00:00:00.000Z">2024-04-23</time></span
            >
          </div>
        </a>
        <a href="https://adr.decentraland.org/adr/ADR-255" class="post-item" title="Texture tweens">
          <div class="article-title status-Living">
            <span>ADR-255 - Texture tweens <span class="status">Living</span></span>
            <span class="type-label"
              ><span>RFC</span> <time datetime="2024-12-02T00:00:00.000Z">2024-12-02</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-285"
          class="post-item"
          title="Friend Request Protocol V2"
        >
          <div class="article-title status-Living">
            <span>ADR-285 - Friend Request Protocol V2 <span class="status">Living</span></span>
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2025-07-25T00:00:00.000Z">2025-07-25</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-289"
          class="post-item"
          title="Explorer Client Scenes Signed Fetch"
        >
          <div class="article-title status-Living">
            <span
              >ADR-289 - Explorer Client Scenes Signed Fetch
              <span class="status">Living</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2025-11-07T00:00:00.000Z">2025-11-07</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-290"
          class="post-item"
          title="Remove Profile Snapshots"
        >
          <div class="article-title status-Living">
            <span>ADR-290 - Remove Profile Snapshots <span class="status">Living</span></span>
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2025-11-10T00:00:00.000Z">2025-11-10</time></span
            >
          </div>
        </a>
        <h2>Final</h2>
        <a
          href="https://adr.decentraland.org/adr/ADR-4"
          class="post-item"
          title="Collections architecture in L1 &amp; L2"
        >
          <div class="article-title status-Final">
            <span
              >ADR-4 - Collections architecture in L1 &amp; L2
              <span class="status">Final</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2020-10-13T00:00:00.000Z">2020-10-13</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-7"
          class="post-item"
          title="Archive standards repository"
        >
          <div class="article-title status-Final">
            <span>ADR-7 - Archive standards repository <span class="status">Final</span></span>
            <span class="type-label"
              ><span>Meta</span> <time datetime="2020-10-16T00:00:00.000Z">2020-10-16</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-12"
          class="post-item"
          title="Documentation as a priority"
        >
          <div class="article-title status-Final">
            <span>ADR-12 - Documentation as a priority <span class="status">Final</span></span>
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2020-10-29T00:00:00.000Z">2020-10-29</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-14"
          class="post-item"
          title="L1 &amp; L2 Governance Smart Contracts Architecture"
        >
          <div class="article-title status-Final">
            <span
              >ADR-14 - L1 &amp; L2 Governance Smart Contracts Architecture
              <span class="status">Final</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2020-11-03T00:00:00.000Z">2020-11-03</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-15"
          class="post-item"
          title="L1 &amp; L2 Collections Approval Flow"
        >
          <div class="article-title status-Final">
            <span
              >ADR-15 - L1 &amp; L2 Collections Approval Flow
              <span class="status">Final</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2020-11-05T00:00:00.000Z">2020-11-05</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-17"
          class="post-item"
          title="Wearable Collection Approval And Economics"
        >
          <div class="article-title status-Final">
            <span
              >ADR-17 - Wearable Collection Approval And Economics
              <span class="status">Final</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2020-11-16T00:00:00.000Z">2020-11-16</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-19"
          class="post-item"
          title="L2 Roadmap: Stage 1 &amp; Stage 2 alternatives"
        >
          <div class="article-title status-Final">
            <span
              >ADR-19 - L2 Roadmap: Stage 1 &amp; Stage 2 alternatives
              <span class="status">Final</span></span
            >
            <span class="type-label"
              ><span>Meta</span> <time datetime="2020-12-03T00:00:00.000Z">2020-12-03</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-78"
          class="post-item"
          title="Ropsten To Goerli Migration"
        >
          <div class="article-title status-Final">
            <span>ADR-78 - Ropsten To Goerli Migration <span class="status">Final</span></span>
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2022-08-18T00:00:00.000Z">2022-08-18</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-143"
          class="post-item"
          title="Social service authentication"
        >
          <div class="article-title status-Final">
            <span>ADR-143 - Social service authentication <span class="status">Final</span></span>
            <span class="type-label"
              ><span>RFC</span> <time datetime="2022-11-28T00:00:00.000Z">2022-11-28</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-158"
          class="post-item"
          title="Enforce contents field present in profile deployment"
        >
          <div class="article-title status-Final">
            <span
              >ADR-158 - Enforce contents field present in profile deployment
              <span class="status">Final</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2022-12-22T00:00:00.000Z">2022-12-22</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-186"
          class="post-item"
          title="Place Identifiers"
        >
          <div class="article-title status-Final">
            <span>ADR-186 - Place Identifiers <span class="status">Final</span></span>
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2023-02-06T00:00:00.000Z">2023-02-06</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-277"
          class="post-item"
          title="Introducing the Deprecated State for ADRs"
        >
          <div class="article-title status-Final">
            <span
              >ADR-277 - Introducing the Deprecated State for ADRs
              <span class="status">Final</span></span
            >
            <span class="type-label"
              ><span>Meta</span> <time datetime="2024-11-15T00:00:00.000Z">2024-11-15</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-280"
          class="post-item"
          title="Binary Management in Creator Hub"
        >
          <div class="article-title status-Final">
            <span
              >ADR-280 - Binary Management in Creator Hub <span class="status">Final</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2025-01-15T00:00:00.000Z">2025-01-15</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-281"
          class="post-item"
          title="Items in Decentraland tooling"
        >
          <div class="article-title status-Final">
            <span>ADR-281 - Items in Decentraland tooling <span class="status">Final</span></span>
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2025-01-16T00:00:00.000Z">2025-01-16</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-282"
          class="post-item"
          title="Decentraland Inspector"
        >
          <div class="article-title status-Final">
            <span>ADR-282 - Decentraland Inspector <span class="status">Final</span></span>
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2025-01-17T00:00:00.000Z">2025-01-17</time></span
            >
          </div>
        </a>
        <h2>Review</h2>
        <a
          href="https://adr.decentraland.org/adr/ADR-137"
          class="post-item"
          title="Technical Assessment for the new Friend Request"
        >
          <div class="article-title status-Review">
            <span
              >ADR-137 - Technical Assessment for the new Friend Request
              <span class="status">Review</span></span
            >
            <span class="type-label"
              ><span>RFC</span> <time datetime="2022-11-02T00:00:00.000Z">2022-11-02</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-175"
          class="post-item"
          title="Remove assets from Renderer&#x27;s build. Addressables Integration"
        >
          <div class="article-title status-Review">
            <span
              >ADR-175 - Remove assets from Renderer&#x27;s build. Addressables Integration
              <span class="status">Review</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2023-01-16T00:00:00.000Z">2023-01-16</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-183"
          class="post-item"
          title="Favorite Places"
        >
          <div class="article-title status-Review">
            <span>ADR-183 - Favorite Places <span class="status">Review</span></span>
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2023-02-07T00:00:00.000Z">2023-02-07</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-203"
          class="post-item"
          title="Authentication Mechanism for Friendship WebSocket Service"
        >
          <div class="article-title status-Review">
            <span
              >ADR-203 - Authentication Mechanism for Friendship WebSocket Service
              <span class="status">Review</span></span
            >
            <span class="type-label"
              ><span>RFC</span> <time datetime="2023-03-31T00:00:00.000Z">2023-03-31</time></span
            >
          </div>
        </a>
        <a href="https://adr.decentraland.org/adr/ADR-213" class="post-item" title="Quests UI">
          <div class="article-title status-Review">
            <span>ADR-213 - Quests UI <span class="status">Review</span></span>
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2023-04-17T00:00:00.000Z">2023-04-17</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-232"
          class="post-item"
          title="Add validation that prevents repeated wearables in profiles"
        >
          <div class="article-title status-Review">
            <span
              >ADR-232 - Add validation that prevents repeated wearables in profiles
              <span class="status">Review</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2023-05-09T00:00:00.000Z">2023-05-09</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-236"
          class="post-item"
          title="Add validation that prevents scene thumbnails from being URLs"
        >
          <div class="article-title status-Review">
            <span
              >ADR-236 - Add validation that prevents scene thumbnails from being URLs
              <span class="status">Review</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2023-05-12T00:00:00.000Z">2023-05-12</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-250"
          class="post-item"
          title="Explorer Map Standard"
        >
          <div class="article-title status-Review">
            <span>ADR-250 - Explorer Map Standard <span class="status">Review</span></span>
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2024-05-13T00:00:00.000Z">2024-05-13</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-251"
          class="post-item"
          title="Offchain Marketplace"
        >
          <div class="article-title status-Review">
            <span>ADR-251 - Offchain Marketplace <span class="status">Review</span></span>
            <span class="type-label"
              ><span>RFC</span> <time datetime="2024-09-12T00:00:00.000Z">2024-09-12</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-252"
          class="post-item"
          title="Third Party Registry V3"
        >
          <div class="article-title status-Review">
            <span>ADR-252 - Third Party Registry V3 <span class="status">Review</span></span>
            <span class="type-label"
              ><span>RFC</span> <time datetime="2024-10-01T00:00:00.000Z">2024-10-01</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-284"
          class="post-item"
          title="Private voice chat"
        >
          <div class="article-title status-Review">
            <span>ADR-284 - Private voice chat <span class="status">Review</span></span>
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2025-06-30T00:00:00.000Z">2025-06-30</time></span
            >
          </div>
        </a>
        <h2>Draft</h2>
        <a
          href="https://adr.decentraland.org/adr/COMPONENT-TEMPLATE"
          class="post-item"
          title="ComponentName SDK Component"
        >
          <div class="article-title status-Draft">
            <span>ADR-0 - ComponentName SDK Component <span class="status">Draft</span></span>
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2020-02-20T00:00:00.000Z">2020-02-20</time></span
            >
          </div>
        </a>
        <a href="https://adr.decentraland.org/adr/ADR-49" class="post-item" title="Signed Fetch V2">
          <div class="article-title status-Draft">
            <span>ADR-49 - Signed Fetch V2 <span class="status">Draft</span></span>
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2022-01-26T00:00:00.000Z">2022-01-26</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-61"
          class="post-item"
          title="Blur Effect For UI"
        >
          <div class="article-title status-Draft">
            <span>ADR-61 - Blur Effect For UI <span class="status">Draft</span></span>
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2022-03-11T00:00:00.000Z">2022-03-11</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-64"
          class="post-item"
          title="Points of interest (POIs)"
        >
          <div class="article-title status-Draft">
            <span>ADR-64 - Points of interest (POIs) <span class="status">Draft</span></span>
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2022-03-22T00:00:00.000Z">2022-03-22</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-82"
          class="post-item"
          title="Mesh name of pointer events for GLTF in ECS7"
        >
          <div class="article-title status-Draft">
            <span
              >ADR-82 - Mesh name of pointer events for GLTF in ECS7
              <span class="status">Draft</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2022-10-06T00:00:00.000Z">2022-10-06</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-102"
          class="post-item"
          title="Decentraland Protocol for Explorers"
        >
          <div class="article-title status-Draft">
            <span
              >ADR-102 - Decentraland Protocol for Explorers <span class="status">Draft</span></span
            >
            <span class="type-label"
              ><span>RFC</span> <time datetime="2022-09-13T00:00:00.000Z">2022-09-13</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-107"
          class="post-item"
          title="Decentraland RPC Streams"
        >
          <div class="article-title status-Draft">
            <span>ADR-107 - Decentraland RPC Streams <span class="status">Draft</span></span>
            <span class="type-label"
              ><span>RFC</span> <time datetime="2022-09-21T00:00:00.000Z">2022-09-21</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-109"
          class="post-item"
          title="On-chain validators"
        >
          <div class="article-title status-Draft">
            <span>ADR-109 - On-chain validators <span class="status">Draft</span></span>
            <span class="type-label"
              ><span>RFC</span> <time datetime="2022-09-28T00:00:00.000Z">2022-09-28</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-145"
          class="post-item"
          title="Pick Realm Algorithm V2"
        >
          <div class="article-title status-Draft">
            <span>ADR-145 - Pick Realm Algorithm V2 <span class="status">Draft</span></span>
            <span class="type-label"
              ><span>RFC</span> <time datetime="2022-11-28T00:00:00.000Z">2022-11-28</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-162"
          class="post-item"
          title="Extend auth chain to include permissions"
        >
          <div class="article-title status-Draft">
            <span
              >ADR-162 - Extend auth chain to include permissions
              <span class="status">Draft</span></span
            >
            <span class="type-label"
              ><span>RFC</span> <time datetime="2022-12-28T00:00:00.000Z">2022-12-28</time></span
            >
          </div>
        </a>
        <a href="https://adr.decentraland.org/adr/ADR-164" class="post-item" title="Quests PoC">
          <div class="article-title status-Draft">
            <span>ADR-164 - Quests PoC <span class="status">Draft</span></span>
            <span class="type-label"
              ><span>RFC</span> <time datetime="2022-12-28T00:00:00.000Z">2022-12-28</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-194"
          class="post-item"
          title="Quests PoC - User tracking"
        >
          <div class="article-title status-Draft">
            <span>ADR-194 - Quests PoC - User tracking <span class="status">Draft</span></span>
            <span class="type-label"
              ><span>RFC</span> <time datetime="2023-03-10T00:00:00.000Z">2023-03-10</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-206"
          class="post-item"
          title="Back-end dependencies for the new Backpack V2"
        >
          <div class="article-title status-Draft">
            <span
              >ADR-206 - Back-end dependencies for the new Backpack V2
              <span class="status">Draft</span></span
            >
            <span class="type-label"
              ><span>RFC</span> <time datetime="2023-04-17T00:00:00.000Z">2023-04-17</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-226"
          class="post-item"
          title="Lambdas API Review"
        >
          <div class="article-title status-Draft">
            <span>ADR-226 - Lambdas API Review <span class="status">Draft</span></span>
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2023-04-28T00:00:00.000Z">2023-04-28</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-257"
          class="post-item"
          title="Avatar rotation when moving player"
        >
          <div class="article-title status-Draft">
            <span
              >ADR-257 - Avatar rotation when moving player <span class="status">Draft</span></span
            >
            <span class="type-label"
              ><span>RFC</span> <time datetime="2025-01-03T00:00:00.000Z">2025-01-03</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-278"
          class="post-item"
          title="VRM Export Control for Wearables"
        >
          <div class="article-title status-Draft">
            <span
              >ADR-278 - VRM Export Control for Wearables <span class="status">Draft</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2025-01-13T00:00:00.000Z">2025-01-13</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-279"
          class="post-item"
          title="Wearable Outline Compatibility Metadata"
        >
          <div class="article-title status-Draft">
            <span
              >ADR-279 - Wearable Outline Compatibility Metadata
              <span class="status">Draft</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2025-01-13T00:00:00.000Z">2025-01-13</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-287"
          class="post-item"
          title="Update Emote schema with outcomes (Social Emotes)"
        >
          <div class="article-title status-Draft">
            <span
              >ADR-287 - Update Emote schema with outcomes (Social Emotes)
              <span class="status">Draft</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2025-09-01T00:00:00.000Z">2025-09-01</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-291"
          class="post-item"
          title="ECS-based plugin system for Explorer"
        >
          <div class="article-title status-Draft">
            <span
              >ADR-291 - ECS-based plugin system for Explorer
              <span class="status">Draft</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2026-03-23T00:00:00.000Z">2026-03-23</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-292"
          class="post-item"
          title="Explorer avatar rendering pipeline"
        >
          <div class="article-title status-Draft">
            <span
              >ADR-292 - Explorer avatar rendering pipeline <span class="status">Draft</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2026-03-23T00:00:00.000Z">2026-03-23</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-293"
          class="post-item"
          title="Explorer emotes system"
        >
          <div class="article-title status-Draft">
            <span>ADR-293 - Explorer emotes system <span class="status">Draft</span></span>
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2026-03-23T00:00:00.000Z">2026-03-23</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-294"
          class="post-item"
          title="Explorer ECS runtime architecture"
        >
          <div class="article-title status-Draft">
            <span
              >ADR-294 - Explorer ECS runtime architecture <span class="status">Draft</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2026-03-23T00:00:00.000Z">2026-03-23</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-295"
          class="post-item"
          title="Explorer realm modifiers for Worlds"
        >
          <div class="article-title status-Draft">
            <span
              >ADR-295 - Explorer realm modifiers for Worlds <span class="status">Draft</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2026-03-23T00:00:00.000Z">2026-03-23</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-296"
          class="post-item"
          title="Explorer unreleased wearables and emotes preview"
        >
          <div class="article-title status-Draft">
            <span
              >ADR-296 - Explorer unreleased wearables and emotes preview
              <span class="status">Draft</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2026-03-26T00:00:00.000Z">2026-03-26</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-316"
          class="post-item"
          title="Wearable Spring Bones"
        >
          <div class="article-title status-Draft">
            <span>ADR-316 - Wearable Spring Bones <span class="status">Draft</span></span>
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2026-03-13T00:00:00.000Z">2026-03-13</time></span
            >
          </div>
        </a>
        <h2>LastCall</h2>
        <h2>Stagnant</h2>
        <a
          href="https://adr.decentraland.org/adr/ADR-8"
          class="post-item"
          title="DAO content servers and local content servers"
        >
          <div class="article-title status-Stagnant">
            <span
              >ADR-8 - DAO content servers and local content servers
              <span class="status">Stagnant</span></span
            >
            <span class="type-label"
              ><span>Meta</span> <time datetime="2020-10-16T00:00:00.000Z">2020-10-16</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-9"
          class="post-item"
          title="DecentralandInterface evolution plan"
        >
          <div class="article-title status-Stagnant">
            <span
              >ADR-9 - DecentralandInterface evolution plan
              <span class="status">Stagnant</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2020-10-22T00:00:00.000Z">2020-10-22</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-11"
          class="post-item"
          title="Add version to content-as-bundle URL"
        >
          <div class="article-title status-Stagnant">
            <span
              >ADR-11 - Add version to content-as-bundle URL
              <span class="status">Stagnant</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2020-10-26T00:00:00.000Z">2020-10-26</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-21"
          class="post-item"
          title="Update cycle of catalysts"
        >
          <div class="article-title status-Stagnant">
            <span>ADR-21 - Update cycle of catalysts <span class="status">Stagnant</span></span>
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2020-12-14T00:00:00.000Z">2020-12-14</time></span
            >
          </div>
        </a>
        <h2>Withdrawn</h2>
        <a
          href="https://adr.decentraland.org/adr/ADR-2"
          class="post-item"
          title="State sync for builder-in-world"
        >
          <div class="article-title status-Withdrawn">
            <span
              >ADR-2 - State sync for builder-in-world <span class="status">Withdrawn</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2020-10-06T00:00:00.000Z">2020-10-06</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-3"
          class="post-item"
          title="Explorer packages organization"
        >
          <div class="article-title status-Withdrawn">
            <span
              >ADR-3 - Explorer packages organization <span class="status">Withdrawn</span></span
            >
            <span class="type-label"
              ><span>Meta</span> <time datetime="2020-10-08T00:00:00.000Z">2020-10-08</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-5"
          class="post-item"
          title="How to organize ADR files"
        >
          <div class="article-title status-Withdrawn">
            <span>ADR-5 - How to organize ADR files <span class="status">Withdrawn</span></span>
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2020-10-15T00:00:00.000Z">2020-10-15</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-10"
          class="post-item"
          title="Deployment debouncing"
        >
          <div class="article-title status-Withdrawn">
            <span>ADR-10 - Deployment debouncing <span class="status">Withdrawn</span></span>
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2020-10-26T00:00:00.000Z">2020-10-26</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-13"
          class="post-item"
          title="Custom UI modes for builder in world"
        >
          <div class="article-title status-Withdrawn">
            <span
              >ADR-13 - Custom UI modes for builder in world
              <span class="status">Withdrawn</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2020-11-02T00:00:00.000Z">2020-11-02</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-18"
          class="post-item"
          title="Content mappings flow for explorer and builder in-world"
        >
          <div class="article-title status-Withdrawn">
            <span
              >ADR-18 - Content mappings flow for explorer and builder in-world
              <span class="status">Withdrawn</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2020-11-19T00:00:00.000Z">2020-11-19</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-23"
          class="post-item"
          title="Entities meta-data flow for builder in-world"
        >
          <div class="article-title status-Withdrawn">
            <span
              >ADR-23 - Entities meta-data flow for builder in-world
              <span class="status">Withdrawn</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2021-02-03T00:00:00.000Z">2021-02-03</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-31"
          class="post-item"
          title="Signin/signup Kernel&lt;&gt;Website"
        >
          <div class="article-title status-Withdrawn">
            <span
              >ADR-31 - Signin/signup Kernel&lt;&gt;Website
              <span class="status">Withdrawn</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2021-07-05T00:00:00.000Z">2021-07-05</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-43"
          class="post-item"
          title="Catalyst API and Protocol refinement"
        >
          <div class="article-title status-Withdrawn">
            <span
              >ADR-43 - Catalyst API and Protocol refinement
              <span class="status">Withdrawn</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2021-11-09T00:00:00.000Z">2021-11-09</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-50"
          class="post-item"
          title="solated mode for scenes (Builder mode)"
        >
          <div class="article-title status-Withdrawn">
            <span
              >ADR-50 - solated mode for scenes (Builder mode)
              <span class="status">Withdrawn</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2021-12-03T00:00:00.000Z">2021-12-03</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-101"
          class="post-item"
          title="Move loading screen logic from kernel to renderer"
        >
          <div class="article-title status-Withdrawn">
            <span
              >ADR-101 - Move loading screen logic from kernel to renderer
              <span class="status">Withdrawn</span></span
            >
            <span class="type-label"
              ><span>RFC</span> <time datetime="2022-08-17T00:00:00.000Z">2022-08-17</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-106"
          class="post-item"
          title="Kernel services code generation"
        >
          <div class="article-title status-Withdrawn">
            <span
              >ADR-106 - Kernel services code generation <span class="status">Withdrawn</span></span
            >
            <span class="type-label"
              ><span>RFC</span> <time datetime="2022-09-19T00:00:00.000Z">2022-09-19</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-114"
          class="post-item"
          title="P2P adapter with routing"
        >
          <div class="article-title status-Withdrawn">
            <span>ADR-114 - P2P adapter with routing <span class="status">Withdrawn</span></span>
            <span class="type-label"
              ><span>RFC</span> <time datetime="2022-10-17T00:00:00.000Z">2022-10-17</time></span
            >
          </div>
        </a>
        <h2>Deprecated</h2>
        <a
          href="https://adr.decentraland.org/adr/ADR-16"
          class="post-item"
          title="Unity data store architecture"
        >
          <div class="article-title status-Deprecated">
            <span
              >ADR-16 - Unity data store architecture <span class="status">Deprecated</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2020-11-05T00:00:00.000Z">2020-11-05</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-20"
          class="post-item"
          title="Explorer Settings Panel Architecture"
        >
          <div class="article-title status-Deprecated">
            <span
              >ADR-20 - Explorer Settings Panel Architecture
              <span class="status">Deprecated</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2020-12-11T00:00:00.000Z">2020-12-11</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-24"
          class="post-item"
          title="Decouple kernel and unity APIs"
        >
          <div class="article-title status-Deprecated">
            <span
              >ADR-24 - Decouple kernel and unity APIs <span class="status">Deprecated</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2021-04-06T00:00:00.000Z">2021-04-06</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-25"
          class="post-item"
          title="Explorer repositories decoupling"
        >
          <div class="article-title status-Deprecated">
            <span
              >ADR-25 - Explorer repositories decoupling
              <span class="status">Deprecated</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2021-04-16T00:00:00.000Z">2021-04-16</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-26"
          class="post-item"
          title="Port signup screen to unity"
        >
          <div class="article-title status-Deprecated">
            <span>ADR-26 - Port signup screen to unity <span class="status">Deprecated</span></span>
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2020-06-08T00:00:00.000Z">2020-06-08</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-27"
          class="post-item"
          title="Port loading screen to unity"
        >
          <div class="article-title status-Deprecated">
            <span
              >ADR-27 - Port loading screen to unity <span class="status">Deprecated</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2020-06-14T00:00:00.000Z">2020-06-14</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-29"
          class="post-item"
          title="Refactor HUD control"
        >
          <div class="article-title status-Deprecated">
            <span>ADR-29 - Refactor HUD control <span class="status">Deprecated</span></span>
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2021-06-18T00:00:00.000Z">2021-06-18</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-36"
          class="post-item"
          title="Kernel repository separation"
        >
          <div class="article-title status-Deprecated">
            <span
              >ADR-36 - Kernel repository separation <span class="status">Deprecated</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2021-07-27T00:00:00.000Z">2021-07-27</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-37"
          class="post-item"
          title="Explorer Desktop Launcher Technology"
        >
          <div class="article-title status-Deprecated">
            <span
              >ADR-37 - Explorer Desktop Launcher Technology
              <span class="status">Deprecated</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2021-07-30T00:00:00.000Z">2021-07-30</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-38"
          class="post-item"
          title="Communication between Desktop unity and Kernel"
        >
          <div class="article-title status-Deprecated">
            <span
              >ADR-38 - Communication between Desktop unity and Kernel
              <span class="status">Deprecated</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2021-08-05T00:00:00.000Z">2021-08-05</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-40"
          class="post-item"
          title="DCL UI dependencies upgrades"
        >
          <div class="article-title status-Deprecated">
            <span
              >ADR-40 - DCL UI dependencies upgrades <span class="status">Deprecated</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2021-08-27T00:00:00.000Z">2021-08-27</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-53"
          class="post-item"
          title="Test collections in the explorer"
        >
          <div class="article-title status-Deprecated">
            <span
              >ADR-53 - Test collections in the explorer
              <span class="status">Deprecated</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2022-01-20T00:00:00.000Z">2022-01-20</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-56"
          class="post-item"
          title="Plugin pattern for Renderer features"
        >
          <div class="article-title status-Deprecated">
            <span
              >ADR-56 - Plugin pattern for Renderer features
              <span class="status">Deprecated</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2022-01-26T00:00:00.000Z">2022-01-26</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-65"
          class="post-item"
          title="Avatar System for Renderer (Unity)"
        >
          <div class="article-title status-Deprecated">
            <span
              >ADR-65 - Avatar System for Renderer (Unity)
              <span class="status">Deprecated</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2022-04-07T00:00:00.000Z">2022-04-07</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-66"
          class="post-item"
          title="Emotes System for Renderer (Unity)"
        >
          <div class="article-title status-Deprecated">
            <span
              >ADR-66 - Emotes System for Renderer (Unity)
              <span class="status">Deprecated</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2022-04-07T00:00:00.000Z">2022-04-07</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-67"
          class="post-item"
          title="Runtime Architecture For Renderer"
        >
          <div class="article-title status-Deprecated">
            <span
              >ADR-67 - Runtime Architecture For Renderer
              <span class="status">Deprecated</span></span
            >
            <span class="type-label"
              ><span>Standards Track</span>
              <time datetime="2022-04-27T00:00:00.000Z">2022-04-27</time></span
            >
          </div>
        </a>
        <a
          href="https://adr.decentraland.org/adr/ADR-128"
          class="post-item"
          title="Realms modifiers for Worlds in Renderer"
        >
          <div class="article-title status-Deprecated">
            <span
              >ADR-128 - Realms modifiers for Worlds in Renderer
              <span class="status">Deprecated</span></span
            >
            <span class="type-label"
              ><span>RFC</span> <time datetime="2021-11-15T00:00:00.000Z">2021-11-15</time></span
            >
          </div>
        </a>

        <h2>License</h2>

        Copyright and related rights waived via <a href="/LICENSE">CC0-1.0</a>.
      </section>
    </main>
    <script src="https://cdn.jsdelivr.net/npm/mermaid/dist/mermaid.min.js"></script>
    <script>
      mermaid.sequenceConfig = {
        diagramMarginX: 0,
        diagramMarginY: 0,
      }
      mermaid.initialize({ startOnLoad: true, fontFamily: "sans-serif" })
      mermaid.init(undefined, ".language-mermaid")
      for (const dot of document.querySelectorAll(".language-x-dot")) {
        const figure = document.createElement("figure")
        const pre = dot.parentElement
        figure.appendChild(dot)
        pre.parentElement.replaceChild(figure, pre)
      }
    </script>
  </body>
</html>
