탄성 검색에 기여
=============================
Elasticsearch는 오픈 소스 프로젝트이며 우리는 지역 사회로부터 기여를 받고 싶습니다 - 당신! 튜토리얼 또는 블로그 게시물 작성, 문서 개선, 버그 보고서 및 기능 요청 제출 또는 Elasticsearch 자체에 통합 될 수있는 코드 작성 등 여러 가지 방법으로 기여할 수 있습니다.

버그 보고서
-----------

Elasticsearch에서 버그를 발견했다고 생각되면 먼저 최신 버전의 Elasticsearch 에 대해 테스트하고 있는지 확인 하십시오. 문제는 이미 해결되었을 수 있습니다. 그렇지 않은 경우 비슷한 문제가 이미 발생한 경우 GitHub에서 문제 목록 을 검색하십시오 .

버그 재현을 준비 할 수 있다면 매우 유용합니다. 다시 말해, 버그를 확인하기 위해 실행할 수있는 작은 테스트 케이스를 제공하십시오. 이를 통해 문제를 쉽게 찾고 수정할 수 있습니다. 테스트 케이스는 curl터미널에 복사하여 붙여 넣을 수있는 명령 으로 제공되어야합니다 . 예를 들면 다음과 같습니다.

```sh
# delete the index
curl -XDELETE localhost:9200/test

# insert a document
curl -XPUT localhost:9200/test/test/1 -d '{
 "title": "test document"
}'

# this should return XXXX but instead returns YYY
curl ....
```

최대한 많은 정보를 제공하십시오. 실제로 데이터가 색인되는 방식에 따라 문제가 쿼리에 있다고 생각할 수 있습니다. 문제를 쉽게 재현 할 수 있으면 빠를 확률이 높아집니다.

기능 요청
----------------


자신이 Elasticsearch에없는 기능을 원한다면 아마 혼자가 아닙니다. 비슷한 요구가있는 다른 사람들도있을 수 밖에 없습니다. Elasticsearch가 현재 보유하고있는 많은 기능은 사용자가 필요로하기 때문에 추가되었습니다. GitHub 의 [문제목록](https://github.com/elastic/elasticsearch/issues) 에서 문제를 열어 보고 싶은 기능, 필요한 이유 및 문제 해결 방법을 설명합니다.

기여한 코드 및 문서 변경
-------------------------------------------
Elasticsearch에 기여하고 싶은 버그 수정이나 새로운 기능이 있으면 먼저 해당 문제를 찾거나 열어보십시오. 무엇을하고 싶은지 이야기하십시오. 누군가가 이미 작업 중이거나 변경을 구현하기 전에 알아야 할 특정 문제가있을 수 있습니다.

우리는 참여자들과 협력하여 코드 채택을 즐깁니다. 문제를 해결하는 데는 여러 가지 방법이 있으며 너무 많은 코드를 작성하기 전에 최선의 방법을 찾는 것이 중요합니다.

[엘라스틱 저장소](https://github.com/elastic/) 에 기여하는 프로세스 는 비슷합니다. 개별 프로젝트에 대한 세부 사항은 아래에서 확인할 수 있습니다.

### Fork and clone the repository

You will need to fork the main Elasticsearch code or documentation repository and clone it to your local machine. See
[github help page](https://help.github.com/articles/fork-a-repo) for help.

Further instructions for specific projects are given below.

### Submitting your changes

Once your changes and tests are ready to submit for review:

1. Test your changes

    Run the test suite to make sure that nothing is broken. See the
[TESTING](TESTING.asciidoc) file for help running tests.

2. Sign the Contributor License Agreement

    Please make sure you have signed our [Contributor License Agreement](https://www.elastic.co/contributor-agreement/). We are not asking you to assign copyright to us, but to give us the right to distribute your code without restriction. We ask this of all contributors in order to assure our users of the origin and continuing existence of the code. You only need to sign the CLA once.

3. Rebase your changes

    Update your local repository with the most recent code from the main Elasticsearch repository, and rebase your branch on top of the latest master branch. We prefer your initial changes to be squashed into a single commit. Later, if we ask you to make changes, add them as separate commits.  This makes them easier to review.  As a final step before merging we will either ask you to squash all commits yourself or we'll do it for you.


4. Submit a pull request

    Push your local changes to your forked copy of the repository and [submit a pull request](https://help.github.com/articles/using-pull-requests). In the pull request, choose a title which sums up the changes that you have made, and in the body provide more details about what your changes do. Also mention the number of the issue where discussion has taken place, eg "Closes #123".

Then sit back and wait. There will probably be discussion about the pull request and, if any changes are needed, we would love to work with you to get your pull request merged into Elasticsearch.

Please adhere to the general guideline that you should never force push
to a publicly shared branch. Once you have opened your pull request, you
should consider your branch publicly shared. Instead of force pushing
you can just add incremental commits; this is generally easier on your
reviewers. If you need to pick up changes from master, you can merge
master into your branch. A reviewer might ask you to rebase a
long-running pull request in which case force pushing is okay for that
request. Note that squashing at the end of the review process should
also not be done, that can be done when the pull request is [integrated
via GitHub](https://github.com/blog/2141-squash-your-commits).

Elasticsearch 코드베이스에 기여
------------------------------------------

**저장소:** [https://github.com/elastic/elasticsearch](https://github.com/elastic/elasticsearch)

Elasticsearch를 빌드 시스템으로 사용하므로 [Gradle](http://gradle.org)이 설치되어 있는지 확인하십시오 . Gradle은 성공적으로 빌드하려면 버전 3.3 이상이어야합니다.

Eclipse 및 IntelliJ IDE에서 개발을 지원합니다. Eclipse의 경우 우리가 지원하는 최소 버전은 [Eclipse Oxygen][eclipse] (version 4.7)입니다. IntelliJ의 경우 우리가 지원하는 최소 버전은 [IntelliJ 2017.2][intellij] 입니다.

이클립스 사용자는 자동으로 IDE를 구성 할 수 있습니다. `gradle eclipse` 후 `File: Import: Existing Projects into Workspace`. 옵션을 선택하십시오 `Search for nested projects`. 또한 `eclipse.ini` GC 오버 헤드 오류를 피하기 위해 Eclipse를 수정하여 2048m 힙을 사용하고 있는지 확인해야 합니다.

IntelliJ에 사용자는 자동으로 IDE를 구성 할 수 있습니다.  `gradle idea` 후 `File->New Project From Existing Sources`. 소스 디렉토리의 루트에 포인트를 선택 `Import project from external model->Gradle`, 수 있습니다 `Use auto-import`. 또한 IDEA 2017.2 이상에서 직접 테스트를 실행하려면 IDEA 실행 시작 프로그램을 사용하지 않도록 설정해야합니다.이 실행 프로그램은 JVM 옵션 을 추가하여 수행 할 수 있습니다 `-Didea.no.launcher=true`
[JVM option](https://intellij-support.jetbrains.com/hc/en-us/articles/206544869-Configuring-JVM-options-and-platform-properties) 


Elasticsearch 코드베이스는 Java를 많이 사용 assert하며 테스트 실행자는 JVM에서 어설 션을 활성화해야합니다. 이는 -ea시작할 때 플래그 를 JVM에 전달하여 수행 할 수 있습니다 .

IntelliJ의 경우 이동하여 `Run->Edit Configurations...->Defaults->JUnit->VM options`로 이동하여, `-ea` 를 입력하십시오.

이클립스를 들어, `Preferences->Java->Installed JREs`로 이동 및 `VM Arguments`에 `-ea` 추가
Please follow these formatting guidelines:

* Java 들여 쓰기는 4 공백입니다.
* 선 너비는 140 자입니다.
* 나머지는 Java 코딩 표준에 맡겨져 있습니다.
* 불필요한 형식 변경을 방지하려면 "저장시 자동 포맷"을 비활성화하십시오. 이렇게하면 불필요한 형식이 변경되어 리뷰가 훨씬 어려워집니다. IDE가 수정 된 청크 만 포맷 할 수 있다면 괜찮습니다.
* 와일드 카드 가져 오기 ( import foo.bar.baz.*)는 금지되어 빌드가 실패합니다. 귀하의 IDE가 그것을 만들지 못하도록 길들이려 시도하십시오. 귀하의 IDE가 포함되지 않은 경우 귀하의 IDE에 대한 지침과 함께이 문서에 대한 PR을 보내주십시오.
 * Eclipse : `Preferences->Java->Code Style->Organize Imports`. "`Number of (static )? imports needed for .*`" 레이블이 붙은 두 개의 상자가 있습니다 . 그들의 가치를 99999 또는 다른 어리석은 높은 가치에 놓으십시오.
 * IntelliJ : `Preferences->Editor->Code Style->Java->Imports`. 이 두 가지 구성 옵션은 다음과 같습니다`Class count to use import with '*'` 및 `Names count to use static import with '*'`. 그들의 가치를 99999 또는 다른 어리석은 높은 가치에 놓으십시오.
* 수입 주문에 대해 너무 걱정하지 마십시오. 변경하지는 말고 IDE와의 싸움에 대해 걱정하지 마십시오.

소스에서 배포판을 만들려면 다음을 실행하십시오. :

```sh
cd elasticsearch/
gradle assemble
```

아래에서 새롭게 빌드 된 패키지를 찾을 수 있습니다: `./distribution/(deb|rpm|tar|zip)/build/distributions/`.

변경 사항을 제출하기 전에 테스트 스위트를 실행하여 아무 것도 손상되지 않았는지 확인하십시오.:

```sh
gradle check
```

Contributing as part of a class
-------------------------------
In general Elasticsearch is happy to accept contributions that were created as
part of a class but strongly advise against making the contribution as part of
the class. So if you have code you wrote for a class feel free to submit it.

Please, please, please do not assign contributing to Elasticsearch as part of a
class. If you really want to assign writing code for Elasticsearch as an
assignment then the code contributions should be made to your private clone and
opening PRs against the primary Elasticsearch clone must be optional, fully
voluntary, not for a grade, and without any deadlines.

Because:

* While the code review process is likely very educational, it can take wildly
varying amounts of time depending on who is available, where the change is, and
how deep the change is. There is no way to predict how long it will take unless
we rush.
* We do not rush reviews without a very, very good reason. Class deadlines
aren't a good enough reason for us to rush reviews.
* We deeply discourage opening a PR you don't intend to work through the entire
code review process because it wastes our time.
* We don't have the capacity to absorb an entire class full of new contributors,
especially when they are unlikely to become long time contributors.

Finally, we require that you run `gradle check` before submitting a
non-documentation contribution. This is mentioned above, but it is worth
repeating in this section because it has come up in this context.