\# URL Shortener - DevOps Final



Node.js/Express URL shortener (port 3000), deployed to a Google Cloud VM with Docker and Ansible.



\## Build and run with Docker

&#x20;   docker build -t url-shortener .

&#x20;   docker run -d --name url-shortener -p 3000:3000 url-shortener



Open http://localhost:3000. Remove with `docker rm -f url-shortener`.



\## Ansible setup

Install the required collection on the control machine:

&#x20;   ansible-galaxy collection install community.docker



Edit `inventory.ini`: set `ansible\_host` (VM external IP), `ansible\_user`, and

`ansible\_ssh\_private\_key\_file`. Edit `repo\_url` in `deploy.yml` to point at my fork.

`BASE\_URL` is set to http://VM\_IP:3000.



\## Run the playbook

&#x20;   ansible-playbook -i inventory.ini deploy.yml



Rerunning is safe. Docker and git installs are idempotent, the image is rebuilt

only when the repo changes, and the single named container is recreated only when

the image changes.



\## Verify with curl (run on the VM)

&#x20;   curl -i http://localhost:3000/

&#x20;   curl -i -X POST http://localhost:3000/api/shorten -H 'Content-Type: application/json' -d '{"url":"https://example.com"}'

&#x20;   (run the same request again: expect 200 and "existing": true)

&#x20;   curl -i http://localhost:3000/CODE

&#x20;   curl -i -X POST http://localhost:3000/api/shorten -H 'Content-Type: application/json' -d '{"url":"not-a-url"}'



\## Changes to the provided app

Added an `existing` boolean to the /api/shorten responses (false on 201, true on 200).



\## LLM usage

TODO: write this in my own words.

