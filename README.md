pipeline{
agent any
stages{
stage("Clone Repository")
steps{
git branch:"main",
url:"https://github.com/DhanyashreeVK/prg_3.git"
}
}
stage("Status")
steps{
echo "Successfully fetched the repo"
}
}
}
}
