For releases, we're using git flow as well. As we're not having any version numbers in the code, it's rather easy. The only thing to pay attention to is the release versioning scheme, which is yyyy-mm-dd. With that said,

    git flow release start yyyy-mm-dd
    git flow release finish yyyy-mm-dd # type something like "yyyy-mm-dd release"
    git push
    git push --tags