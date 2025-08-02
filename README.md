## 🚀 Instant IBM watsonx Assistant in Your Browser

Unlock dynamic, real-time conversational AI on any webpage! This HTML file comes pre-wired with a tiny script that:

- **Integrates** with your Watson Assistant instance  
- **Auto-loads** the latest Watson Chat widget  
- **Renders** the chat UI seamlessly once the page is ready  

Just clone the repo, open the HTML, and start chatting!

<summary>🛠️ Rendering Script</summary>

```bash
<script>
  window.watsonAssistantChatOptions = {
    integrationID: "71ac2464-d986-447e-b5d6-e634dccef967",  // ← Replace with your Integration ID
    region:        "au-syd",                             // ← e.g. us-south, eu-gb, au-syd
    serviceInstanceID: "62bacc25-3d4d-4317-8d83-d2cf361511f0", // ← Your Service Instance ID
    onLoad: function(instance) {
      instance.render().then(() => {
        console.log("✅ Watson chat widget loaded.");
      });
    }
  };

  // Slight delay to ensure the DOM is ready, then inject the Watson Chat script
  setTimeout(function() {
    const t = document.createElement('script');
    t.src = `https://web-chat.global.assistant.watson.appdomain.cloud/versions/` +
            (window.watsonAssistantChatOptions.clientVersion || 'latest') +
            `/WatsonAssistantChatEntry.js`;
    document.head.appendChild(t);
  }, 1000);
</script>
'''