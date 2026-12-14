FROM gcr.io/oss-fuzz-base/base-builder-python@sha256:519fa5a987e08af36052cb26ca80a0e6005b95b8c36acccf858b68a00b24bbd9
COPY . $SRC/mssql-ocp-migrate
WORKDIR $SRC/mssql-ocp-migrate
COPY .clusterfuzzlite/build.sh $SRC/
