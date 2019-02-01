### Pod 강제 삭제 (Force Delete StatefulSet Pods)
``kubectl delete pods <pod> --grace-period=0 --force``

링크 : https://kubernetes.io/docs/tasks/run-application/force-delete-stateful-set-pod/

### Pod 일괄 삭제
``kubectl -n <namespace> get pods | grep <keyword> | awk '{print $1}' | xargs kubectl -n <namespace> delete pod``



