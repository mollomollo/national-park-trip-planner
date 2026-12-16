# National Park Trip Planner Agent

A Python agent that plans a trip to a U.S. national park by chaining calls to a small language model running locally through Ollama. No API keys are needed.

Built for DS219 at Boston University, Spring 2026.

## How it works

The user picks a park, and the agent runs five steps, passing earlier results into later prompts:

1. **Itinerary:** two days of activities based on the park's best season and top attractions
2. **Packing list:** a checklist built from the itinerary and the park's recommended gear
3. **Travel tips:** nearby airports, campgrounds and a fun fact
4. **Trip summary:** a short summary that combines the itinerary, packing list and travel tips
5. **Wildlife guide:** animals the traveler might see, with a safety tip

The full plan is saved to a text file named after the park, such as `yellowstone_trip_plan.txt`.

Parks available: Yellowstone, Yosemite, Grand Canyon, Zion, Great Smoky Mountains, Acadia and Olympic.

## Run it

Requires Python 3 and [Ollama](https://ollama.com).

```
ollama pull smollm2:1.7b
pip install requests
python park_agent.py
```

Ollama must be running before you start the agent.
