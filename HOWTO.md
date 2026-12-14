# Reproduce the Lightwell Java demo in a GitHub fork

Use a personal GitHub.com fork to rehearse the demo. The **Renovate** workflow opens pull requests that pin Lightwell rebuilds in `pom.xml`. The **Container build** workflow verifies that the application builds with those pins. A successful demo shows a Renovate PR with an `.rhlw-` version and a passing container build for that PR.

You need a GitHub.com account with permission to create a fork and manage its Actions settings. The demo uses public Maven repositories. Keep the application in a demo environment because the baseline intentionally includes dependencies with known vulnerabilities.

## 1. Fork the baseline project

1. Open [lightwell-experience/lightwell-java-demo-app](https://github.com/lightwell-experience/lightwell-java-demo-app) and select **Fork**.
2. Choose your personal account as **Owner**, leave **Copy the main branch only** selected, and select **Create fork**.
3. In your fork, open `pom.xml` on `main`. Confirm that Woodstox is pinned to `6.0.3` and that `renovate.json` and both workflow files are present. If you want a before-and-after SBOM comparison, save the baseline SBOM using [step 5](#5-verify-the-packaged-versions-or-compare-sboms) before merging any PRs.

## 2. Enable Actions and allow Renovate to open PRs

1. In your fork, open **Actions** and enable workflows if prompted. Select **Renovate** in the sidebar and click **Enable workflow** if it is disabled.
2. Go to **Settings → Actions → General**. Confirm that the Actions policy allows `actions/checkout` and `renovatebot/github-action`.
3. Under **Workflow permissions**, select **Allow GitHub Actions to create and approve pull requests** and save. Leave the default token permission setting as it is. The Renovate workflow declares the write permissions it needs.
4. For this rehearsal, leave `RENOVATE_TOKEN` unset. The workflow falls back to the fork's built-in `GITHUB_TOKEN`. If you want the container check to start automatically on bot-created PRs, configure an approved GitHub App installation token or PAT with access to the fork as the repository Actions secret `RENOVATE_TOKEN`. [GitHub Actions settings](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/enabling-features-for-your-repository/managing-github-actions-settings-for-a-repository) · [GitHub token and workflow triggers](https://docs.github.com/en/actions/concepts/security/github_token)

## 3. Run Renovate on the fork

For a live rehearsal, give the Lightwell Maven updates room in the first run. On your fork's `main` branch, edit `renovate.json` and add `"prHourlyLimit": 6,` directly after `"matchDatasources": ["maven"],` in the existing Lightwell registry rule. Commit that configuration change to your fork. It raises the threshold only for the Maven updates matched by that rule. The default limit of two new PRs per hour can be used up by the two UBI image updates, and merging those PRs leaves them counted for the hour. [Renovate's hourly PR limit](https://docs.renovatebot.com/configuration-options/#prhourlylimit)

1. Open **Actions → Renovate → Run workflow** on your fork.
2. Select `main`, keep `logLevel` at `info`, and select **Run workflow**.
3. Open the new run and inspect the **Run Renovate** step. The workflow passes the fork's repository name to Renovate, so it processes the fork directly. A successful run indicates that Renovate completed its check. The PR diff in the next step shows whether it found a Lightwell rebuild. [Running a workflow manually](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/manually-run-a-workflow) · [Renovate fork processing](https://docs.renovatebot.com/configuration-options/#forkprocessing)

## 4. Create Baseline SBOM

 To inspect the packaged versions or save SBOMs for comparison later, use Java 17, Maven, and `jq` locally. Replace `YOUR-LOGIN` with your GitHub.com username and build the baseline from your fork.

```bash
git clone https://github.com/YOUR-LOGIN/lightwell-java-demo-app.git
cd lightwell-java-demo-app
mvn clean package
cp target/bom.json baseline-bom.json
```


## 5. Review and build a Lightwell update

1. Open **Pull requests** in your fork. Choose a Renovate PR that updates a Maven dependency to an `.rhlw-` version. Check that the PR base is your fork's `main`.
2. Open **Files changed** and inspect the version change in `pom.xml`. For example, the Woodstox PR changes `6.0.3` to `6.0.3.rhlw-00001`. Other demo updates include org.json, JsonPath, and the Spring Framework pins. The registry determines which rebuilds are currently available.
3. If the PR shows a workflow approval banner, select **Approve workflows to run**. GitHub queues this approval when the workflow creates the PR with the built-in token. [Approval behavior for the built-in token](https://docs.github.com/en/actions/concepts/security/github_token)
4. Open the **Container build** workflow run from the PR's **Checks** tab or under **Actions → Container build**. In the **Build image** step, confirm that Maven reports `BUILD SUCCESS` and that the workflow finishes successfully. The `Containerfile` builds with Java 17 and copies the executable JAR and Maven SBOM into the image.
5. Merge the PR into your fork's `main` if you want to keep the update. Repeat for the other Lightwell PRs you want in the combined demo build.

## 6. Verify the packaged versions or compare SBOMs

After merging the desired PRs, run the following in the same clone.

```bash
git pull --ff-only origin main
mvn clean package
cp target/bom.json remediated-bom.json
jq -r '.components[] | select((.version // "") | contains(".rhlw-")) | "\(.group):\(.name) \(.version)"' remediated-bom.json
```

Look for the coordinates from the merged PRs in the output. Use the generated SBOM for the resolved versions, since the demo dashboard displays baseline version labels. For a vulnerability comparison, upload both CycloneDX SBOMs to Red Hat Trusted Profile Analyzer. Generate your comparison files locally because the stock container workflow packages the SBOM inside the image on the runner.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| **Renovate** or **Run workflow** is missing | Enable Actions on the fork and confirm that `.github/workflows/renovate.yml` is on its default branch. |
| Renovate cannot open PRs | Check **Allow GitHub Actions to create and approve pull requests** and any repository or organization policy. If using a secret, confirm that its token has access to the fork. |
| Renovate opens only container-image PRs | Run with `logLevel: debug`. If Maven entries have a `newVersion` containing `.rhlw-` and the log says `Hourly PRs limit reached`, apply the Maven rule setting in step 3 and rerun. With the default limit, wait until an hour after the first image PR was opened to make a slot available. |
| Renovate reports Maven lookup warnings | In the debug log, check whether Woodstox, org.json, JsonPath, or the Spring Framework packages have an `.rhlw-` candidate. The public demo registry has a limited selection, so some other coordinates can report `no-result` during a successful lookup run. |
| A workflow-file update fails with a token permission error | The Lightwell updates change `pom.xml`. Updating files under `.github/workflows/` also requires a token with workflow write permission. [Renovate action token requirements](https://github.com/renovatebot/github-action/blob/v48.0.1/README.md#special-token-requirements-when-using-the-github-actions-manager) |
| The container build is waiting | Open the PR in your fork and look for **Approve workflows to run**. If the build started and failed, open its log to check which artifact or base image the runner could not resolve. |

## Adapting for GitHub Enterprise

Check the GitHub edition and hostname before repeating the demo. A successful personal fork run verifies the GitHub.com flow. With an enterprise edition, the equivalent PR and build should be verified according to the specific enterprise policies.

- **GitHub Enterprise Cloud on GitHub.com.** Follow the same flow in an approved organization or repository. Check the organization's fork policy, allowed Actions, runner access, and policy for bot-created PRs. [Organization Actions settings](https://docs.github.com/en/organizations/managing-organization-settings/disabling-or-limiting-github-actions-for-your-organization)
- **GitHub Enterprise Cloud on GHE.com.** Confirm the API endpoint and token setup with your administrator, along with the same Actions and runner policies.
- **GitHub Enterprise Server.** Import or mirror the public demo into a repository on your own instance. Use a Docker-capable self-hosted Linux runner and update the `runs-on` labels in both workflows. Make the required public actions available through GitHub Connect or action sync. Configure Renovate's `RENOVATE_ENDPOINT` with the instance API URL, such as `https://github.example.com/api/v3/`, and use credentials issued for that instance. Check PR workflow approval behavior for the installed Server version. [GitHub Enterprise Server Actions setup](https://docs.github.com/en/enterprise-server%403.21/admin/managing-github-actions-for-your-enterprise/getting-started-with-github-actions-for-github-enterprise-server/getting-started-with-github-actions-for-github-enterprise-server) · [Renovate's GitHub Enterprise Server configuration](https://docs.renovatebot.com/modules/platform/github/)
- **Enterprise network access.** Verify that Renovate can read the pinned Lightwell preset on GitHub.com and that the runners can reach the Renovate image registry, Maven repositories, and Red Hat container registry. If the customer mirrors the preset internally, preserve its pinned revision and use Renovate's `local>` syntax. [Renovate preset resolution](https://docs.renovatebot.com/config-presets/)
