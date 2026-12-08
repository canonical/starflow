.. meta::
    :description: Explanation of the Starcraft team's principles, practices and goals for AI-driven development.

.. _explanation-ai-standards:

AI standards
============

This page explains the Starcraft team's principles, practices, and goals for AI-driven
development.

What we believe in
------------------

Open source
~~~~~~~~~~~

We prefer open-source harnesses and open-weight models when possible. `OpenRouter
<https://openrouter.ai>`__ is our preferred inference provider due to its wide
selection of open-weight models.

Freedom in local development
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

We purposely don't prescribe particular models or harnesses. New tools, techniques, and
ideas spread best when we have the autonomy to experiment and share our findings.

Additionally, the AI landscape is changing rapidly, so a standard could be obsolete by
the time we've finished adopting it.

Common practices in team development
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

While we leave local development to individual choice, our team practices
are deliberate and shared. To minimize churn, we try to anticipate the direction or
standards the industry is centralizing on and align with them.

What we're doing
----------------

Agent files
~~~~~~~~~~~

We follow the `AGENTS.md spec <https://agents.md/>`__ to provide context to agents. Our
agent files are written by humans, as their primary purpose is to provide context that
agents can't derive for themselves. To conserve the agent's context window and
improve adherence, our agent files are concise and non-repetitive.

Agent files are managed as code. `Starbase <https://github.com/canonical/starbase>`__
holds a common agent file template for all our repositories and each repository
customizes this common agent file. Periodic updates from Starbase ensure changes to the
template are synced across all repositories.

Skills for development
~~~~~~~~~~~~~~~~~~~~~~

Skills used for maintaining our code live in `canonical/copilot-collections <https://github.com/canonical/copilot-collections/tree/main/groups/starcraft/skills>`__.
They are distributed with the same workflow as the instructions. We have one skill for
updating Starbase, to keep shared processes and standards in sync.

Skills for using craft apps
~~~~~~~~~~~~~~~~~~~~~~~~~~~

Skills for using craft apps are in the `skills-private <https://github.com/canonical/skills-private/tree/main/skills/engineering/craft-debug>`__
repository. We have one skill for debugging builds of craft artifacts, such as snaps
or rocks.

Personal bot accounts
~~~~~~~~~~~~~~~~~~~~~

When doing AI-driven development, maintainers should use their own GitHub bot account or
the Copilot bot to interact with our repositories. This makes it easier to distinguish
a maintainer's own work from purely AI-driven work. To reduce the burden on other
maintainers, the bot's owner is the first human reviewer of its PRs and issues.

Reviews
~~~~~~~

Every PR gets a first review from a Copilot bot before a maintainer looks at it. This
policy is enforced as code, using rulesets in Starcraft's
`GitHub Terraform config <https://github.com/canonical/canonical-repo-automation>`__.

Reviewer bots follow `GitHub Copilot instructions
<https://docs.github.com/en/copilot/concepts/prompting-and-context/custom-instructions>`__.
Starcraft's instructions live in `canonical/copilot-collections <https://github.com/canonical/copilot-collections/tree/main/groups/starcraft/instructions>`__.
The instructions provide Starcraft-specific documentation style
guidance for the review bots, reviewer bot practices, and code comment conventions.

Instructions are synced across all repositories with a `GitHub workflow
<https://github.com/canonical/copilot-collections/blob/main/.github/workflows/auto_updat
e_collections.yaml>`__.


Where we're going
-----------------

AI adoption is a continuous process and these goals indicate where we're heading.

More autonomy for agents
~~~~~~~~~~~~~~~~~~~~~~~~

We intend to codify our review policies to match how PRs and issues move today. Reviews
are a bottleneck in our development lifecycle and there are scenarios where some PRs
need less oversight from maintainers.

We plan to utilize our bot account for repetitive tasks. For example, it will run the
Starbase update skill across our repositories on a recurring basis.

Bundling skills for using craft apps
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

We plan to bundle skills in each app's snap and inform agents how to access them, so the
skills are on hand wherever the app is used. Skills may also be provided in a `workshop
<https://github.com/canonical/workshop>`__.
