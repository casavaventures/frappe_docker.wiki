Docker Image Build Commands

execute below command from root folder 

 export APPS_JSON_BASE64=$(base64 -w 0 casava/apps-casava.json)

 docker build \
 --build-arg=FRAPPE_PATH=https://github.com/frappe/frappe \
 --build-arg=FRAPPE_BRANCH=version-15 \
 --build-arg=APPS_JSON_BASE64=$APPS_JSON_BASE64 \
 --tag=custom:15 \
 --file=images/layered/Containerfile .


----------------

 docker build --no-cache \
 --build-arg=FRAPPE_PATH=https://github.com/casavaventures/frappe \
 --build-arg=FRAPPE_BRANCH=release \
 --build-arg=APPS_JSON_BASE64=$APPS_JSON_BASE64 \
 --tag=erp-ventures:1.0.0 \
 --tag=erp-ventures:latest \
 --file=images/layered/Containerfile .

 docker push erp-ventures:latest


 if you wnat to build the docker image without cache
 docker build --no-cache -t myimage:latest