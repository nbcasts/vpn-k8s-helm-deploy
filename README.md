# Usage

```
      - name: Deploy
        uses: nbcasts/vpn-k8s-helm-deploy@v1
        with:
          image_label: latest
          github_token: ${{ secrets.GITHUB_TOKEN }}
          kubeconfig: ${{ secrets.KUBECONFIG }}
          kubeconfig_context: the-x-context
          helm_command: helm upgrade my-app-release-name ./my-chart --set "ingress.hosts[0].host=my-cool-url.example.com"
          helm_namespace: my-k8s-namespace
          vpn_wireguard_endpoint: ${{ vars.VPN_WIREGUARD_ENDPOINT }}
          vpn_wireguard_endpoint_public_key: ${{ vars.VPN_WIREGUARD_ENDPOINT_PUBLIC_KEY }}
          vpn_wireguard_ips: ${{ vars.VPN_WIREGUARD_IPS }}
          vpn_wireguard_allowed_ips: ${{ vars.VPN_WIREGUARD_ALLOWED_IPS }}
          vpn_wireguard_private_key: ${{ secrets.VPN_WIREGUARD_PRIVATE_KEY }}
          vpn_wireguard_preshared_key: ${{ secrets.VPN_WIREGUARD_PRESHARED_KEY }}
```

## Another registry

The image comes from `ghcr.io/<owner>/<repository>` unless the caller says otherwise:

```
          registry: docker.io
          image_name: my-user/my-app
          registry_username: ${{ vars.DOCKERHUB_USERNAME }}
          registry_password: ${{ secrets.DOCKERHUB_TOKEN }}
```

`github_token` is only sent to `ghcr.io`. For any other registry, leave `registry_password` out
if the image is public, and the action does not log in.
