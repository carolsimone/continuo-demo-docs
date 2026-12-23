# The Python project of the demo estate: the engine-matched runtime base plus
# this project's ODCS contracts and scripts. One image serves every node this
# project declares; the harness picks the node from NODE_ID at run time.
#
# The base is continuo-python-runtime 0.22.0, the runtime continuo 0.27.0
# validates with. Keep this tag equal to the runtime that CI uses to validate
# and pack the contracts (RUNTIME_VERSION in .github/workflows/ci.yml): the
# harness checks the image against the released content hash when a node
# starts.
FROM ghcr.io/carolsimone/continuo-python-runtime-postgres:v0.22.0
COPY contracts/ /app/contracts/
COPY scripts/ /app/scripts/
# The runtime base already sets USER 65532:65532. continuo runs every Job
# under Kubernetes' Restricted settings, which start only an image whose user
# is named by number and is not root, and a Python node runs as the user its
# image names. The harness only reads its baked contracts and scripts and
# writes only to the warehouse, so nothing here changes ownership.
