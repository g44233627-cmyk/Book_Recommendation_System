\## 🚀 Instant IBM watsonx Assistant in Your Browser



Unlock dynamic, real-time conversational AI on any webpage! This HTML file comes pre-wired with a tiny script that:



\- \*\*Integrates\*\* with your Watson Assistant instance  

\- \*\*Auto-loads\*\* the latest Watson Chat widget  

\- \*\*Renders\*\* the chat UI seamlessly once the page is ready  



Just clone the repo, open the HTML, and start chatting!



<details>

<summary>🛠️ Rendering Script</summary>



```html

<script>

&nbsp; window.watsonAssistantChatOptions = {

&nbsp;   integrationID: "71ac2464-d986-447e-b5d6-e634dccef967",  // ← Replace with your Integration ID

&nbsp;   region:        "au-syd",                             // ← e.g. us-south, eu-gb, au-syd

&nbsp;   serviceInstanceID: "62bacc25-3d4d-4317-8d83-d2cf361511f0", // ← Your Service Instance ID

&nbsp;   onLoad: function(instance) {

&nbsp;     instance.render().then(() => {

&nbsp;       console.log("✅ Watson chat widget loaded.");

&nbsp;     });

&nbsp;   }

&nbsp; };



&nbsp; // Slight delay to ensure the DOM is ready, then inject the Watson Chat script

&nbsp; setTimeout(function() {

&nbsp;   const t = document.createElement('script');

&nbsp;   t.src = `https://web-chat.global.assistant.watson.appdomain.cloud/versions/` +

&nbsp;           (window.watsonAssistantChatOptions.clientVersion || 'latest') +

&nbsp;           `/WatsonAssistantChatEntry.js`;

&nbsp;   document.head.appendChild(t);

&nbsp; }, 1000);

</script>



