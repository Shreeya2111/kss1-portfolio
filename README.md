# KSS-1

My portfolio, built as a small space station you can walk around in.

**Live:** https://ks-shreeya.vercel.app (update this once deployed)

Each module docked to the station is a project or internship from my CV. You dock, walk inside, and the stations in the room show how that system actually works: my real code where the repo is public, and small working simulations of the main ideas.

If you just want the text, every module has a "Read about this module" button, and the station map has a link to the full CV.

## The modules

1. **CampusVote** – nomination system for the University of Hyderabad student elections (Flask, OTP login, four-level review)
2. **Serverless Object Detection API** – YOLOv5 as an OpenFaaS function on Kubernetes
3. **IoT Event Trust Framework** – MQTT and Apache NiFi feeding a trust engine (my MCA project)
4. **AgriSutra** – voice assistant for farmers on AWS (Transcribe, Bedrock, Polly), built at an AWS hackathon
5. **Chat with PDFs** – a LangChain + FAISS chatbot over multiple PDFs
6. **IIT Kharagpur** – research internship on LLMs for legal assistance and confidence on tax queries
7. **KPMG India** – academic trainee, predictive maintenance for server failures
8. **RAKSHA KAVACH** – our Smart India Hackathon 2025 entry (college-level winner)

## Controls

- `W A S D` or arrow keys to walk, drag to look around
- `E` or click to inspect a station
- `Shift` to walk faster
- `Esc` to see all modules
- Walk out through the exit door to go back to the station map

The gold path on the floor and the map in the corner show the order of stations in each room.

## How it's made

- One `index.html`, no build step and no framework
- [Three.js](https://threejs.org/) r128 for the 3D scenes, loaded from a CDN
- All textures, signs and screens are drawn in code with the Canvas API, so there are no image assets
- Coastlines on the Earth come from [Natural Earth](https://www.naturalearthdata.com/) data (public domain)
- Background music is `bgm.mp3`, which needs to sit next to `index.html`

## Running it locally

Any static server works:

```
python -m http.server 8000
```

then open http://localhost:8000. Opening the file directly also works in most browsers, but the music may not load.

## A few honest notes

- Where a project's source isn't public (KPMG, IIT KGP, the IoT framework), the rooms show the standard approach for that kind of system, not my private code.
- KPMG client data is confidential, so every number in that room is made up.
- Progress is only remembered for the current tab, so every visit starts fresh.

## Contact

K.S. Shreeya · ksshreeya2020@gmail.com · [GitHub](https://github.com/Shreeya2111)
