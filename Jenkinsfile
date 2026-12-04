pipeline {
    agent any

    parameters {
        string(
            name: 'APPROVAL_REQUEST_ID',
            defaultValue: '',
            description: 'Set by the DevOps Approval Portal when a change request is submitted.'
        )
    }

    environment {
        WEBHOOK_SECRET = credentials('JENKINS_WEBHOOK_SECRET')
        PORTAL_JOB_NAME = 'aprooval_spike_3'
    }

    stages {

        stage('Determine Gate') {
            steps {
                script {
                    env.SOURCE_BRANCH = env.BRANCH_NAME ?: env.GIT_BRANCH?.replaceFirst(/^origin\//, '')
                    env.PARENT_REQUEST_ID = ''

                    def lastCommitMessage = sh(
                        script: 'git log -1 --pretty=%B',
                        returnStdout: true
                    ).trim()
                    def parentMatch = lastCommitMessage =~ /change-request:([a-f0-9]{24})/
                    if (parentMatch.find()) {
                        env.PARENT_REQUEST_ID = parentMatch.group(1)
                    }
                    env.ACTIVE_REQUEST_ID = params.APPROVAL_REQUEST_ID?.trim() ?: env.PARENT_REQUEST_ID
                    env.FUNCTIONAL_ONLY = (env.SOURCE_BRANCH == 'uat' && env.PARENT_REQUEST_ID) ? 'true' : 'false'
                    echo "APPROVAL_REQUEST_ID supplied: ${params.APPROVAL_REQUEST_ID?.trim() ? 'yes' : 'no'}"

                    if (env.SOURCE_BRANCH?.startsWith('feature/')) {
                        env.GATE_STAGE = 'FEATURE_TO_DEV'
                        env.TARGET_BRANCH = 'develop'
                    } else if (env.SOURCE_BRANCH == 'develop') {
                        env.GATE_STAGE = 'DEV_TO_PREPROD'
                        env.TARGET_BRANCH = 'preprod'
                    } else if (env.SOURCE_BRANCH == 'preprod') {
                        env.GATE_STAGE = 'PREPROD_TO_UAT'
                        env.TARGET_BRANCH = 'uat'
                    } else if (env.SOURCE_BRANCH == 'uat') {
                        env.GATE_STAGE = 'UAT_TO_PROD'
                        env.TARGET_BRANCH = 'main'
                    } else {
                        env.GATE_STAGE = 'NONE'
                    }
                    echo "Branch: ${env.SOURCE_BRANCH} -> Gate: ${env.GATE_STAGE} -> Target: ${env.TARGET_BRANCH}"
                }
            }
        }

        stage('Notify Portal') {
            when { expression { env.GATE_STAGE != 'NONE' } }
            steps {
                script {
                    def eventType = params.APPROVAL_REQUEST_ID?.trim()
                        ? 'APPROVAL_STARTED'
                        : (env.FUNCTIONAL_ONLY == 'true' ? 'FUNCTIONAL_APPROVALS_STARTED' : (env.PARENT_REQUEST_ID ? 'CHAIN_CONTINUATION' : 'CHANGE_AVAILABLE'))
                    echo "Portal event: ${eventType}"
                    def payloadMap = [
                        eventType: eventType,
                        jenkinsJobName: env.PORTAL_JOB_NAME,
                        jenkinsFullJobName: env.JOB_NAME,
                        jenkinsBuildNumber: env.BUILD_NUMBER,
                        stage: env.GATE_STAGE,
                        sourceBranch: env.SOURCE_BRANCH,
                        targetBranch: env.TARGET_BRANCH,
                        commits: []
                    ]

                    if (eventType == 'APPROVAL_STARTED') {
                        payloadMap.approvalRequestId = params.APPROVAL_REQUEST_ID.trim()
                        payloadMap.jenkinsInputId = "approval-${env.BUILD_NUMBER}"
                    } else if (eventType == 'CHAIN_CONTINUATION') {
                        payloadMap.parentRequestId = env.PARENT_REQUEST_ID
                        payloadMap.jenkinsInputId = "approval-${env.BUILD_NUMBER}"
                    } else if (eventType == 'FUNCTIONAL_APPROVALS_STARTED') {
                        payloadMap.parentRequestId = env.PARENT_REQUEST_ID
                    } else {
                        payloadMap.chainId = "${env.PORTAL_JOB_NAME}-${env.SOURCE_BRANCH}-${env.BUILD_NUMBER}"
                        payloadMap.authorEmail = sh(
                            script: 'git log -1 --format=%ae',
                            returnStdout: true
                        ).trim()
                    }

                    def payload = groovy.json.JsonOutput.toJson(payloadMap)

                    def portalResponse = httpRequest(
                        url: 'http://localhost:3000/api/jenkins/webhook',
                        httpMode: 'POST',
                        contentType: 'APPLICATION_JSON',
                        requestBody: payload,
                        customHeaders: [[name: 'x-webhook-secret', value: env.WEBHOOK_SECRET]],
                        validResponseCodes: '100:599',
                        consoleLogResponseBody: true
                    )
                    if (portalResponse.status >= 400) {
                        error "Portal rejected ${eventType}: HTTP ${portalResponse.status}"
                    }
                }
            }
        }

        stage('Approval') {
            when {
                expression {
                    env.GATE_STAGE != 'NONE' && env.ACTIVE_REQUEST_ID?.trim() && (env.FUNCTIONAL_ONLY != 'true' || params.APPROVAL_REQUEST_ID?.trim())
                }
            }
            steps {
                script {
                    input id: "approval-${env.BUILD_NUMBER}",
                          message: "Approve ${env.SOURCE_BRANCH} -> ${env.TARGET_BRANCH}?",
                          submitter: 'jenkins-service-account'
                }
            }
        }

        stage('Merge to target branch') {
            when {
                expression {
                    env.GATE_STAGE != 'NONE' && env.ACTIVE_REQUEST_ID?.trim() && (env.FUNCTIONAL_ONLY != 'true' || params.APPROVAL_REQUEST_ID?.trim())
                }
            }
            steps {
                script {
                    def authorName = 'jenkins-service-account'
                    def authorEmail = 'jenkins-bot@nexucon.com'
                    def submittedBy = ''

                    try {
                        def ctxResp = httpRequest(
                            url: "http://localhost:3000/api/jenkins/request-context?requestId=${env.ACTIVE_REQUEST_ID}",
                            httpMode: 'GET',
                            customHeaders: [[name: 'x-webhook-secret', value: env.WEBHOOK_SECRET]],
                            validResponseCodes: '100:599'
                        )
                        if (ctxResp.status == 200 && ctxResp.content) {
                            def ctx = new groovy.json.JsonSlurperClassic().parseText(ctxResp.content)
                            if (ctx?.approvedByName) {
                                authorName = ctx.approvedByName.toString().replaceAll(/[\r\n"\`$<>]/, '').trim() ?: authorName
                            }
                            if (ctx?.approvedByEmail) {
                                authorEmail = ctx.approvedByEmail.toString().replaceAll(/[\r\n"\`$<>]/, '').trim() ?: authorEmail
                            }
                            if (ctx?.submittedBy) {
                                submittedBy = ctx.submittedBy.toString().replaceAll(/[\r\n"\`$<>]/, '').trim()
                            }
                        }
                    } catch (Exception err) {
                        echo "Unable to fetch approver context, falling back to Jenkins bot: ${err.message}"
                    }

                    def commitDetails = "Approved merge: ${env.SOURCE_BRANCH} -> ${env.TARGET_BRANCH} [change-request:${env.ACTIVE_REQUEST_ID}]\n\nApproved-by: ${authorName} <${authorEmail}>"
                    if (submittedBy) {
                        commitDetails += "\nSubmitted-by: ${submittedBy}"
                    }

                    withEnv([
                        "GIT_AUTHOR_NAME=${authorName}",
                        "GIT_AUTHOR_EMAIL=${authorEmail}",
                        "MERGE_COMMIT_MSG=${commitDetails}"
                    ]) {
                        sh '''
                            git config user.email "jenkins-bot@nexucon.com"
                            git config user.name "jenkins-service-account"
                            git fetch origin
                            git checkout "$TARGET_BRANCH"
                            git pull origin "$TARGET_BRANCH"
                            git merge --no-ff "origin/$SOURCE_BRANCH" -m "$MERGE_COMMIT_MSG"
                            git push origin "$TARGET_BRANCH"
                        '''
                    }
                }
            }
        }
    }
}
