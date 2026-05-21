# Logistics Optimization with AI Agents

Hey there! This is a project I put together to explore how AI agents can tackle real-world supply chain and logistics problems. Instead of relying on static optimization algorithms, I wanted to see what happens when you give autonomous agents specific roles and let them figure out the best strategies.

I used **CrewAI** along with Google's **Gemini API** to simulate a team of logistics experts. 

### What this project does

The notebook sets up a couple of AI agents:
1. **Logistics Analyst**: Looks at current operations to spot inefficiencies like transportation delays, poor routing, and inventory bottlenecks.
2. **Optimization Strategist**: Takes the analyst's findings and comes up with actionable, data-driven strategies to fix them.

I tested this setup on three specific product categories that usually have complex supply chains: 
- Consumer Electronics
- Perishable Food Items
- Pharmaceutical Supplies

The agents work together to analyze the logistics for these products and then propose concrete optimization strategies (like route optimization methods, inventory control techniques, and KPIs to track).

### Files in this repo

* `Logistics_Optimization.ipynb`: The main Jupyter notebook. This is where the agents are configured, tasks are defined, and the execution is kicked off.

### How to run it yourself

If you want to play around with this on your own machine:

1. Clone this repository.
2. Make sure you have the dependencies installed. You can install them by running:
   ```bash
   pip install crewai google-generativeai
   ```
3. Open the notebook and find the line where the API key is set. Replace `"YOUR_API_KEY_HERE"` with your actual Google Gemini API key.
4. Run all the cells and watch the agents go to work!

It was a really fun experiment to see how Large Language Models can be applied to operations research, and the insights they generate are surprisingly practical. Feel free to tweak the prompts or add more agents to see what else they can do!
