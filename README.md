<script>
    let apiKey = localStorage.getItem('rgh_key') || '';

    function toggleSettings() {
        const s = document.getElementById('settings');
        s.classList.toggle('hidden');
        s.classList.toggle('flex');
        document.getElementById('api-key').value = apiKey;
    }

    function saveSettings() {
        apiKey = document.getElementById('api-key').value.trim(); // বাড়তি স্পেস মুছে দেবে
        localStorage.setItem('rgh_key', apiKey);
        toggleSettings();
        alert("Settings Updated!");
    }

    async function sendMsg() {
        const input = document.getElementById('user-input');
        const chat = document.getElementById('chat-window');
        const text = input.value.trim();

        if(!text) return;
        if(!apiKey) { alert("Config-এ গিয়ে API Key দাও!"); toggleSettings(); return; }

        chat.innerHTML += `<div class="user-msg"><b>User_@Abdullah:</b><br>${text}</div>`;
        input.value = '';
        chat.scrollTop = chat.scrollHeight;

        const aiDiv = document.createElement('div');
        aiDiv.className = 'bot-msg';
        aiDiv.innerHTML = '<b>RGH_Bot:</b><br>Processing...';
        chat.appendChild(aiDiv);

        try {
            const res = await fetch("https://openrouter.ai/api/v1/chat/completions", {
                method: "POST",
                headers: {
                    "Authorization": "Bearer " + apiKey,
                    "Content-Type": "application/json",
                    "HTTP-Referer": window.location.origin, // এটি কানেকশন এরর কমাবে
                    "X-Title": "RGH Cyber Bot"
                },
                body: JSON.stringify({
                    model: "google/gemini-2.0-flash-lite-preview-02-05:free", // এই মডেলটি ফ্রি এবং ফাস্ট
                    messages: [
                        {role: "system", content: "You are a professional cybersecurity expert for the Red-Green Hex team."},
                        {role: "user", content: text}
                    ]
                })
            });
            
            const data = await res.json();
            
            if (data.error) {
                aiDiv.innerHTML = `<span class="text-red-600">[API ERROR]: ${data.error.message}</span>`;
            } else {
                const reply = data.choices[0].message.content;
                aiDiv.innerHTML = `<b>RGH_Bot:</b><br>${marked.parse(reply)}`;
            }
        } catch (e) {
            aiDiv.innerHTML = `<span class="text-red-600">[CONNECTION ERROR]: ব্রাউজার রিকোয়েস্ট ব্লক করছে। ভিপিএন অফ করে ট্রাই করো।</span>`;
        }
        chat.scrollTop = chat.scrollHeight;
    }
</script>
