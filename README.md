# ssh-deploy

This github action help to ssh to server and deploy your project.

## Usage
```
steps:
    - id: ssh-server
    uses: gaomingyang/ssh-github-action@main
    with:
        SSH_HOST: ${{ secrets.SSH_HOST }}
        SSH_USER: ${{ secrets.SSH_USER }}
        SSH_PORT: ${{ secrets.SSH_PORT }}
        SSH_PRIVATE_KEY: ${{ secrets.SSH_PRIVATE_KEY }}

    - name: run commands on server
    run: |
    ssh ${{ steps.ssh-server.outputs.SERVER_NAME }} ls

```