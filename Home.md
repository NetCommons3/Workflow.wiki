## Workflowプラグインのガイドライン

ワークフローに関連するプラグイン。

### コンポーネント

コンテンツのワークフロー関連で使用するコンポーネント。

#### 定数

	const STATUS_PUBLISHED = '1';
	const STATUS_APPROVED = '2';
	const STATUS_IN_DRAFT = '3';
	const STATUS_DISAPPROVED = '4';

#### WorkflowComponent::parseStatus()

登録アクションでリクエストパラメータ（request->data）からステータスをパースするメソッド

（例）

	if ($this->request->isPost() || $this->request->isPut()) {
		$data = $this->data;
		$data['Announcement']['status'] = $this->Workflow->parseStatus();
		unset($data['Announcement']['id']);
	
		if ($this->Announcement->saveAnnouncement($data)) {
			$this->redirect(NetCommonsUrl::backToPageUrl());
			return;
		}
		$this->NetCommons->handleValidationError($this->Announcement->validationErrors);
	
	} else {
		if (! $this->request->data = $this->Announcement->getAnnouncement()) {
			$this->request->data = $this->Announcement->createAll();
		}
		$this->request->data['Frame'] = Current::read('Frame');
	}


#### WorkflowComponent::getBlockRolePermissions()

ブロックのパーミッションを取得するメソッド。主にブロックの権限設定で使用する

後で、リンク張る


#### その他

上記以外は、[Workflow/Controller/Component/WorkflowComponent.php](https://github.com/NetCommons3/Workflow/blob/master/Controller/Component/WorkflowComponent.php)を参照して下さい。


***

### ビヘイビア

#### 利用方法

	public $actsAs = array(
		'Workflow.Workflow',
	);

#### コンテンツの取得（WorkflowBehavior::getWorkflowContents()）
（例）

	$conditions = array(
		'FaqQuestion.faq_id' => $this->viewVars['faq']['id'],
	);
	if (isset($this->params['named']['category_id'])) {
		$conditions['FaqQuestion.category_id'] = $this->params['named']['category_id'];
	}
	//取得
	$faqQuestions = $this->FaqQuestion->getWorkflowContents('all', array(
		'recursive' => 0,
		'conditions' => $conditions
	));


#### 条件の取得（WorkflowBehavior::getWorkflowConditions()）

権限によって、コンテンツの閲覧できる条件（conditionsのみ）を取得する

	$query['conditions'] = $this->BbsArticle->getWorkflowConditions(array(
		'BbsArticleTree.parent_id' => null,
		'BbsArticle.bbs_id' => $this->viewVars['bbs']['id'],
	));


#### 登録時のバリデーション（WorkflowBehavior::beforeValidate()）

コンテンツのステータスに関するバリデーションを設定する。各プラグインは何もする必要はない。


#### コンテンツの登録（WorkflowBehavior::beforeSave()）

ビヘイビアを設定したModelに対して、ワークフロー関連のフィールドのデータを更新する。各プラグインは何もする必要はない。

#### 権限チェック

* WorkflowBehavior::canReadWorkflowContent()<br>・・・コンテンツの閲覧権限チェック
* WorkflowBehavior::canCreateWorkflowContent()<br>・・・コンテンツの作成権限チェック
* WorkflowBehavior::canEditWorkflowContent()<br>・・・コンテンツの編集権限チェック
* WorkflowBehavior::canDeleteWorkflowContent()<br>・・・コンテンツの削除権限チェック（※一度でも公開した場合は、公開権限があるユーザのみ削除可能とする）

***

### ヘルパ
