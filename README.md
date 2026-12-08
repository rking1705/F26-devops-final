\# URL Shortener - DevOps Final



Node.js/Express URL shortener (port 3000), deployed to a Google Cloud VM with Docker and Ansible.



\## Build and run with Docker

&#x20;   docker build -t url-shortener .

&#x20;   docker run -d --name url-shortener -p 3000:3000 url-shortener



Open http://localhost:3000. Remove with `docker rm -f url-shortener`.



\## Ansible setup



I used two Google Cloud VMs: MAIN (Ansible control machine) and SECONDARY (deployment target).



Install the required collection on the control machine (MAIN):



```bash

ansible-galaxy collection install community.docker

```



Edit `inventory.ini`: set `ansible\_host` (SECONDARY's IP; I used its internal IP

since both VMs are in the same Google Cloud project), `ansible\_user`, and

`ansible\_ssh\_private\_key\_file` (path to the key on MAIN). Edit `repo\_url` in

`deploy.yml` to point at my fork. `BASE\_URL` is set to `http://<SECONDARY IP>:3000`.





\## Run the playbook

&#x20;   ansible-playbook -i inventory.ini deploy.yml





\## Verify with curl (run on the VM)

&#x20;   curl -i http://localhost:3000/

&#x20;   curl -i -X POST http://localhost:3000/api/shorten -H 'Content-Type: application/json' -d '{"url":"https://example.com"}'

&#x20;   (run the same request again: expect 200 and "existing": true)

&#x20;   curl -i http://localhost:3000/CODE

&#x20;   curl -i -X POST http://localhost:3000/api/shorten -H 'Content-Type: application/json' -d '{"url":"not-a-url"}'



\## Changes to the provided app

Added an `existing` boolean to the /api/shorten responses (false on 201, true on 200).



\## LLM usage

I used Claude to help me with this project.

How I used it:



\- Drafting Dockerfile and .dockerignore.
- Structuring deploy.yml and inventory.ini
- Help debug Windows Powershell problems. I was initially unable to use npm due to my script execution policy. Set-ExecutionPolicy Fixed the issue and allowed me to continue.
- Helped with using correct terminal syntax to set up SSH between MAIN VM and SECONDARY.

What I did:



\- Ran everything manually and interpreted/confirmed the results.
- Forked the repo, cloned it, pushed changes as I went.
- Filled in the values and key paths

\- Added the tag that returns "existing :True/False" given 200 or 201 response code.



Verifying results:



\- Initial run through the playbook returned OKs with mostly "changed", installing docker, cloned repo, built image, and started container

\- The second run returned all OKs -> showing how the playbook was effective in making changes and automating the environment setup.

\- I then SSH into my second VM to start running all 5 curl tests to verify functionality and consistency with the expected results.

\- Ran locally with Node, confirmed that my first request returned "existing: False" --> This means there is not currently a shortened version of the URL available.
- Second run returned "existing: True"





My understanding of the project:



\- This application creates shortened versions of URLs by using a 6 hex char code.

\- The Dockerfile copies package\*.json first, 'npm ci' layer is cached and only rebuilds when dependencies change.

\- BASE\_URL is set to my secondary machine's address so that shortened links point to an address for the clients.

\- The app stores links in memory, recreating the container clears them.

