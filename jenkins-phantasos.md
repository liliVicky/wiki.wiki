#!/bin/bash -x
#ntpdate 10.72.54.21
phantasos resource upgrade --mode PUB --pool-type ARK --zuul-project $ZUUL_PROJECT --zuul-change-ids $ZUUL_CHANGE,$ZUUL_PATCHSET --job-name $JOB_NAME --zuul-branch $ZUUL_BRANCH --package-name FusionPlatform,CPS,OM,Keystone,HOT,Upgrade
