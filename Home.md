<h2>Installing</h2>
<p class="col-xs-12">Make sure that you have installed <code>npm</code> and <code>node.js</code> prior to attempting to use the repository. Once this is done, simply download this repository, and run <code>npm install</code> to fetch all of the dependencies for the project.</p>
<br/>
<p class=:col-xs-6 col-xs-offset-3" style="font-size: 8px"><small><em>**Please note that the file <code>server.js</code> is <strong>NOT</strong> required to use the api! That file is only used to test out the calls from the DOTA2 API (for now! ;) )</em></small></p>
<br/>
<h2>Running</h2>
You can test the api out by first starting the server from the <code>server.js</code> file using either of the following commands:
* <code>npm start</code>
* <code>node server.js</code>
<br/>
Once you have started the server successfully, you need to set the API Key that you have obtained from steam. You can get one <a href="http://steamcommunity.com/dev/apikey">here</a>. Then, set the <code>dotaApi.APIKEY</code> to your api key by doing the following. <code>dotaApi.APIKEY = (your api key);</code>. <br/>Now, you can test the api calls by using the routes that are setup on <code>server.js</code>
<br/><h4>Example calls:</h4><br/>
<ul>
   <li>`http://localhost:3000/`</li>
     <ul><li>Returns the root of the application</li></ul>
   <li>`http://localhost:3000/match`</li>
     <ul><li>Returns the 25 most recent matches recorded by the DOTA API. This request is throttled due to the large response returned. Use this sparingly! It does not contain as much useful data as other API calls</li></ul>
   <li>`http://localhost:3000/matchDetails/?match_id=<matchID>`</li>
     <ul><li>Returns detailed information for the match id that is provided as a query parameter</li>
     <li>Running the call: <code>http://localhost:3000/matchDetails/?match_id=2388810286</code> returns the following response in JSON format. <small>(This is shortened on the example, but there is more data than shown below)</small><br/><p>"players": [
      {
        <br/>"account_id": 4294967295,
        <br/>"player_slot": 0,
        <br/>"hero_id": 71,
        <br/>"item_0": 116,
        <br/>"item_1": 92,
        <br/>"item_2": 172,
        <br/>"item_3": 182,
        <br/>"item_4": 63,
        <br/>"item_5": 185,
        <br/>"kills": 2,
        <br/>"deaths": 8,
        <br/>"assists": 16,
        <br/>"leaver_status": 0,
        <br/>"last_hits": 103,
        <br/>"denies": 3,
        <br/>"gold_per_min": 323,
        <br/>"xp_per_min": 407,
        <br/>"level": 19,
        <br/>"gold": 3411,
        <br/>"gold_spent": 10235,
        <br/>"hero_damage": 7474,
        <br/>"tower_damage": 629,
        <br/>"hero_healing": 171,
        <br/>"ability_upgrades": .....</p></li></ul>
</ul>