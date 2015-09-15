## Workflowプラグインのガイドライン

ワークフローに関連するプラグイン。

### <u>コンポーネント</u>

コンテンツのワークフロー関連で使用するコンポーネント。

#### _定数_
	const STATUS_PUBLISHED = '1';
	const STATUS_APPROVED = '2';
	const STATUS_IN_DRAFT = '3';
	const STATUS_DISAPPROVED = '4';

#### _WorkflowComponent::parseStatus()_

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


#### _WorkflowComponent::getBlockRolePermissions()_

ブロックのパーミッションを取得するメソッド。主にブロックの権限設定で使用する

後で、リンク張る


#### _その他_

上記以外は、[Workflow/Controller/Component/WorkflowComponent.php](https://github.com/NetCommons3/Workflow/blob/master/Controller/Component/WorkflowComponent.php)を参照して下さい。


### <u>ビヘイビア</u>

#### _利用方法_

	public $actsAs = array(
		'Workflow.Workflow',
	);

#### _コンテンツの取得_（WorkflowBehavior::getWorkflowContents()）

（使い方 例）

	$conditions = array(
		'FaqQuestion.faq_id' => $this->viewVars['faq']['id'],
	);
	if (isset($this->params['named']['category_id'])) {
		$conditions['FaqQuestion.category_id'] = $this->params['named']['category_id'];
	}
	$faqQuestions = $this->FaqQuestion->getWorkflowContents('all', array(
		'recursive' => 0,
		'conditions' => $conditions
	));


#### _条件の取得_（WorkflowBehavior::getWorkflowConditions()）

権限によって、コンテンツの閲覧できる条件（conditionsのみ）を取得する

（使い方 例）

	$query['conditions'] = $this->BbsArticle->getWorkflowConditions(array(
		'BbsArticleTree.parent_id' => null,
		'BbsArticle.bbs_id' => $this->viewVars['bbs']['id'],
	));


#### _登録時のバリデーション_（WorkflowBehavior::beforeValidate()）

コンテンツのステータスに関するバリデーションを設定する。各プラグインは何もする必要はない。


#### _コンテンツの登録_（WorkflowBehavior::beforeSave()）

ビヘイビアを設定したModelに対して、ワークフロー関連のフィールドのデータを更新する。各プラグインは何もする必要はない。

#### _権限チェック_

##### WorkflowBehavior::canReadWorkflowContent()
コンテンツの閲覧権限チェック

（使い方 例）

	if (! $this->FaqQuestion->canReadWorkflowContent()) {
		$this->throwBadRequest();
		return false;
	}

##### WorkflowBehavior::canCreateWorkflowContent()
コンテンツの作成権限チェック

（使い方 例）

	if (! $this->FaqQuestion->canCreateWorkflowContent()) {
		$this->throwBadRequest();
		return false;
	}


##### WorkflowBehavior::canEditWorkflowContent()
コンテンツの編集権限チェック

（使い方 例）

１．データ取得

	$faqQuestion = $this->FaqQuestion->getWorkflowContents('first', array(
		'recursive' => 0,
		'conditions' => array(
			$this->FaqQuestion->alias . '.faq_id' => $this->viewVars['faq']['id'],
			$this->FaqQuestion->alias . '.key' => $faqQuestionKey
		)
	));


２．権限チェック

	if (! $this->FaqQuestion->canEditWorkflowContent($faqQuestion)) {
		$this->throwBadRequest();
		return false;
	}


##### WorkflowBehavior::canDeleteWorkflowContent()
コンテンツの削除権限チェック（※一度でも公開した場合は、公開権限があるユーザのみ削除可能とする）

（使い方 例）

１．データ取得

	$faqQuestion = $this->FaqQuestion->getWorkflowContents('first', array(
		'recursive' => -1,
		'conditions' => array(
			$this->FaqQuestion->alias . '.faq_id' => $this->data['FaqQuestion']['faq_id'],
			$this->FaqQuestion->alias . '.key' => $this->data['FaqQuestion']['key']
		)
	));


２．権限チェック

	if (! $this->FaqQuestion->canDeleteWorkflowContent($faqQuestion)) {
		$this->throwBadRequest();
		return false;
	}


### <u>ヘルパ</u>

#### _利用方法_

	public $helpers = array(
		'Workflow.Workflow',
	);

#### _ボタン群の表示_（WorkflowHelper::buttons()）

（使い方　例）

	<?php echo $this->Workflow->buttons('FaqQuestion.status'); ?>


#### _承認コメントリストの表示_（WorkflowHelper::comments()）

（使い方　例）

１．CommentBehaviorの設定

	public $actsAs = array(
		'Comments.Comment',
	);

２．Controllerでデータ取得

	$comments = $this->FaqQuestion->getCommentsByContentKey($this->request->data['FaqQuestion']['key']);
	$this->set('comments', $comments);

３．Viewファイルの指定

	<?php echo $this->Workflow->comments(); ?>


#### _コメント入力欄の表示_（WorkflowHelper::inputComment()）

（使い方　例）

１．テーブルにkeyフィールドが必要

２．CommentBehaviorの設定

	public $actsAs = array(
		'Comments.Comment',
	);

３．Viewファイルの指定

	<?php echo $this->Workflow->inputComment('FaqQuestion.status'); ?>

４．登録処理

	CommentBehavior::beforeValidate()で入力チェックをし、CommentBehavior::afterSave()で登録する

５．$this->reqest->data['Block']['key']が必須となる

	<?php echo $this->Form->hidden('Block.key'); ?>


#### _ステータスラベルの表示_（WorkflowHelper::label()）

（使い方　例）

	<?php echo $this->Workflow->label($faqQuestion['FaqQuestion']['status']); ?>


#### _権限チェック_

##### WorkflowHelper::canEdit()
コンテンツの編集権限チェック

（使い方　例）

	<?php if ($this->Workflow->canEdit('FaqQuestion', $faqQuestion)) : ?>
		<div class="text-right">
			<?php echo $this->Button->editLink('', array('key' => $faqQuestion['FaqQuestion']['key']), array(
					'tooltip' => true,
					'iconSize' => 'btn-xs'
				)); ?>
		</div>
	<?php endif; ?>


##### WorkflowHelper::canDelete()
コンテンツの削除権限チェック（※一度でも公開した場合は、公開権限があるユーザのみ削除可能とする）

（使い方　例）

	<?php if ($this->request->params['action'] === 'edit' && $this->Workflow->canDelete('FaqQuestion', $this->data)) : ?>
		<div class="panel-footer text-right">
			<?php echo $this->element('FaqQuestions/delete_form'); ?>
		</div>
	<?php endif; ?>
