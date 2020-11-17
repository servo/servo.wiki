# Governing bodies

The Servo Project has two governing bodies: the Technical Steering Committee, responsible for technical oversight, and the Board, responsible for financial oversight. Servo is a Linux Foundation project.

For more details, and for the minutes of the governing bodies, see the governance section of https://github.com/servo/project.

Servo is a Linux Foundation project.

# Reviewer privileges

After demonstrated competence not only at writing code for a component of Servo, but also at reviewing code within that component, we will consider granting review / merge privileges to new members. If you would like to consider having these permissions, please bring it up with a member of the Technical Steering Committee, and they will verify with an appropriate super-reviewer before granting review / merge privilege.

This verification will involve ensuring that a super-reviewer has ensured the proposed reviewer's reviews are consistent with the expectations of the project.

While review privileges are traditionally project-wide, it is also possible to have specific reviewer privileges for certain repositories. This is controlled using `extra_reviewers` in the Homu config, as opposed to the main reviewers list.

The list of all reviewers' GitHub names is available at: https://github.com/servo/saltfs/blob/master/homu/files/cfg.toml, which is the file that drives our installation of https://github.com/barosl/homu, our autolander and the only approved way to commit changes to the Servo repositories.