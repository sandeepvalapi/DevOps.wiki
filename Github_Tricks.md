This area is used to 

List the branches by date of last commit:

git branch --sort=committerdate | xargs echo





for k in $(git branch | sed /\*/d); do 
  if [[ ! $(git log -1 --since='2 weeks ago' -s $k) ]]; then
    git branch -D $k
  fi
done


